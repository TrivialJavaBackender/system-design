# Fraud Detection — Architecture

## Functional Requirements

- Every payment transaction must be scored before authorization
- Scoring must complete within 100ms P99
- System must support configurable rules (velocity, geolocation, merchant category, amount thresholds)
- Rules can be enabled/disabled without code deployment
- False positive disputes must be reviewable by support team
- Confirmed fraud must trigger card block and user notification
- Fraud patterns and rule effectiveness must be reportable
- Feedback from confirmed fraud/false positives must improve future scoring

## Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| DAU | 10M users |
| Peak RPS (scoring requests) | 10,000 |
| Fraud scoring P99 latency | < 100ms |
| Availability | 99.99% (fail-open = default approve if scoring fails) |
| False positive rate | < 0.5% of legitimate transactions |
| Rule update propagation | < 60 seconds from rule save to active |
| Feature freshness | Real-time velocity features: < 5 seconds stale |

## High-Level Architecture

```mermaid
graph TB
    PS["Payment Service<br/>(calls fraud check)"]
    FS["Fraud Scoring Service<br/>(orchestrator)"]
    RE["Rule Engine<br/>(fast evaluation)"]
    FStore["Feature Store<br/>(Redis — real-time features)"]
    ML["ML Score Service<br/>(optional, async)"]
    RDB[("Rules DB<br/>PostgreSQL")]
    RCACHE["Rules Cache<br/>(Redis)"]
    FDB[("Fraud Events DB<br/>(PostgreSQL)"]
    MQ["SQS Queue<br/>(fraud events)"]
    CM["Case Management<br/>(review queue)"]
    FB["Feedback Processor<br/>(labels → learning)"]
    ANL["Analytics<br/>(fraud reporting)"]

    PS -->|sync, <100ms| FS
    FS --> RE
    FS --> FStore
    RE --> RCACHE
    RCACHE -.loads from.-> RDB
    FS --> FDB
    FS --> MQ
    MQ --> CM
    MQ --> FB
    MQ --> ANL
    FB -.updates.-> RDB
    ML -.async post-auth scoring.-> MQ
```

## Component Breakdown

### Fraud Scoring Service
**Responsibility:** Orchestrates the scoring pipeline. Fetches features from Feature Store. Evaluates rules via Rule Engine. Aggregates into a APPROVE/DECLINE/REVIEW decision. Returns decision synchronously.
**Why one service:** All fraud logic is cohesive. Splitting rule engine and feature fetching into separate services adds network latency within the 100ms budget.

### Rule Engine
**Responsibility:** Evaluates a set of configurable rules against transaction features. Returns matched rules, their scores, and the aggregate decision.
**Implementation:** In-process library within the Fraud Scoring Service. Rules loaded from Redis cache (reloaded every 30 seconds). No network call for rule evaluation — it's pure CPU computation.

### Feature Store (Redis)
**Responsibility:** Stores pre-computed real-time features per user/card/device. Examples: `tx_count_1h:user_123`, `countries_24h:card_456`, `merchant_cat_history:user_123`.
**Why Redis:** Sub-millisecond reads. In-memory. TTL-based expiry for time-windowed counters.

### Rules Database (PostgreSQL)
**Responsibility:** Source of truth for rule definitions. Rules are loaded into Redis cache on change (change detection via polling or CDC).

### Fraud Events Database (PostgreSQL)
**Responsibility:** Immutable log of every scoring decision. Which rules fired, what score was assigned, what features were used. Required for dispute investigation and audit.

### Case Management Service
**Responsibility:** Queue of transactions flagged for manual review (REVIEW decision). Support agents can mark as confirmed fraud (block card) or false positive (clear block).

### Feedback Processor
**Responsibility:** Consumes confirmed fraud/false positive labels. Updates rule effectiveness statistics. Triggers rule threshold adjustments. (ML: generates training labels.)

## Data Models

### rules table
```sql
CREATE TABLE rules (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name         VARCHAR(100) NOT NULL,
    description  TEXT,
    category     VARCHAR(50) NOT NULL,  -- VELOCITY, GEO, AMOUNT, DEVICE, MERCHANT
    condition    JSONB NOT NULL,        -- rule definition in structured format
    action       VARCHAR(20) NOT NULL,  -- DECLINE, REVIEW, FLAG
    score        INTEGER NOT NULL,      -- contribution to fraud score (0-100)
    enabled      BOOLEAN NOT NULL DEFAULT TRUE,
    priority     INTEGER NOT NULL,      -- lower = evaluated first
    created_by   UUID NOT NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Rule condition example (stored as JSONB):
-- {
--   "type": "VELOCITY",
--   "field": "tx_count",
--   "window": "1h",
--   "threshold": 5,
--   "operator": "GT"
-- }

CREATE INDEX idx_rules_enabled_priority ON rules(priority) WHERE enabled = TRUE;
```

### fraud_assessments table (immutable log)
```sql
CREATE TABLE fraud_assessments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_id      UUID NOT NULL,
    user_id         UUID NOT NULL,
    card_token      VARCHAR(64),
    amount          BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL,
    merchant_id     UUID,
    decision        VARCHAR(10) NOT NULL,   -- APPROVE, DECLINE, REVIEW
    fraud_score     INTEGER NOT NULL,       -- 0-100
    fired_rules     JSONB NOT NULL,         -- [{rule_id, rule_name, score}]
    features        JSONB NOT NULL,         -- snapshot of features used
    model_score     DECIMAL(5,4),           -- ML score if available
    latency_ms      INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_assessments_payment ON fraud_assessments(payment_id);
CREATE INDEX idx_assessments_user_created ON fraud_assessments(user_id, created_at DESC);
```

### fraud_cases table (manual review)
```sql
CREATE TABLE fraud_cases (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    assessment_id    UUID NOT NULL REFERENCES fraud_assessments(id),
    payment_id       UUID NOT NULL,
    user_id          UUID NOT NULL,
    status           VARCHAR(20) NOT NULL DEFAULT 'PENDING_REVIEW',
    -- PENDING_REVIEW, CONFIRMED_FRAUD, FALSE_POSITIVE, UNDER_INVESTIGATION
    assigned_to      UUID,         -- support agent user_id
    outcome          VARCHAR(20),  -- CONFIRMED_FRAUD, FALSE_POSITIVE
    outcome_notes    TEXT,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    resolved_at      TIMESTAMPTZ
);
```

### Feature Store schema (Redis keys)
```
# Velocity counters (sliding window using Redis ZSET)
tx_count:{user_id}:1h      → ZSET of timestamps, ZCARD = count in last hour
tx_amount:{user_id}:24h    → ZSET of (timestamp, amount) pairs

# Geographic features
last_country:{user_id}     → STRING (ISO country code), TTL=7d
countries_24h:{user_id}    → SET of country codes in last 24h

# Device features
devices_30d:{user_id}      → SET of device fingerprints in last 30d
last_device:{user_id}      → STRING (device fingerprint), TTL=7d

# Merchant features
merchant_seen:{user_id}:{merchant_id} → BOOL (STRING "1"), TTL=30d

# Card velocity
card_tx_count:{card_token}:1h  → ZSET of timestamps
```

## API Design

### POST /internal/v1/fraud/score — Score a transaction
```
POST /internal/v1/fraud/score
Authorization: Bearer {service-jwt}

Request:
{
  "payment_id":    "pay_01HXYZ",
  "user_id":       "usr_01HXYZ",
  "card_token":    "tok_01HXYZ",
  "amount":        2500,
  "currency":      "GBP",
  "merchant_id":   "mer_01HXYZ",
  "merchant_mcc":  "5411",       // Merchant Category Code
  "merchant_country": "GB",
  "device_id":     "dev_01HXYZ",
  "ip_address":    "1.2.3.4",
  "timestamp":     "2024-01-15T10:30:00Z"
}

Response 200:
{
  "decision":      "APPROVE",    // APPROVE | DECLINE | REVIEW
  "fraud_score":   12,           // 0-100, higher = more suspicious
  "fired_rules":   [
    { "rule_id": "r_001", "name": "HIGH_VELOCITY_1H", "action": "FLAG", "score": 12 }
  ],
  "latency_ms":    45,
  "assessment_id": "ass_01HXYZ"
}
```

### GET /internal/v1/fraud/assessments/{payment_id} — Get assessment details
```
GET /internal/v1/fraud/assessments/pay_01HXYZ

Response 200:
{
  "assessment_id": "ass_01HXYZ",
  "decision":      "DECLINE",
  "fraud_score":   87,
  "fired_rules": [
    { "rule_id": "r_003", "name": "NEW_COUNTRY_HIGH_AMOUNT", "score": 50 },
    { "rule_id": "r_007", "name": "VELOCITY_10_IN_1H", "score": 37 }
  ],
  "features": {
    "tx_count_1h": 11,
    "transaction_country": "RO",
    "user_last_country": "GB",
    "amount": 2500
  }
}
```

### POST /v1/fraud/rules — Create a rule (admin only)
```
POST /v1/fraud/rules
Authorization: Bearer {admin-jwt}

Request:
{
  "name":        "HIGH_VELOCITY_5_IN_1H",
  "description": "More than 5 transactions in 1 hour",
  "category":    "VELOCITY",
  "condition": {
    "type":      "VELOCITY",
    "field":     "tx_count",
    "window":    "1h",
    "threshold": 5,
    "operator":  "GT"
  },
  "action":    "DECLINE",
  "score":     40,
  "priority":  10
}

Response 201:
{ "rule_id": "r_012", "enabled": true }
```

## Step-by-Step Scoring Flow

```
1. Payment Service calls POST /internal/v1/fraud/score (sync, before authorization)
   Deadline: 100ms

2. Fraud Scoring Service — fetch real-time features from Redis (parallel):
   GET tx_count:{user_id}:1h        → sliding window count
   GET countries_24h:{user_id}      → set of recent countries
   GET last_device:{user_id}        → last known device
   GET merchant_seen:{user_id}:{merchant_id} → bool
   Total: ~5ms (all fetched in a Redis pipeline)

3. Fraud Scoring Service — load rules from local Redis cache:
   Rules are pre-loaded from Redis on startup and refreshed every 30s
   Total: ~0ms (in-memory)

4. Rule Engine — evaluate each enabled rule against features:
   For each rule (sorted by priority):
     if rule.condition matches features:
       add rule to fired_rules
       add rule.score to fraud_score
       if rule.action == DECLINE and fraud_score >= 70: break early
   Total: ~5–15ms

5. Fraud Scoring Service — aggregate decision:
   if fraud_score >= 80: decision = DECLINE
   elif fraud_score >= 50: decision = REVIEW
   else: decision = APPROVE

6. Fraud Scoring Service — persist assessment (async, non-blocking):
   INSERT INTO fraud_assessments (...) — written to outbox, committed async
   This does NOT block the response

7. Fraud Scoring Service — update feature store (async):
   ZADD tx_count:{user_id}:1h {timestamp} {payment_id}
   SADD countries_24h:{user_id} {merchant_country}
   SET last_device:{user_id} {device_id}

8. Fraud Scoring Service — return decision to Payment Service
   Total elapsed: ~30–60ms typical, <100ms P99

9. If decision == REVIEW:
   Publish event to SQS → Case Management consumes → creates fraud_case

10. If decision == DECLINE:
    Publish event to SQS → Notification Service → user notified

11. Post-auth (async, does not block payment):
    ML model scores the transaction using richer features
    If ML score >> rule engine score: elevate to manual review
```

## Security

### Authentication
- Fraud scoring endpoint is internal only — not exposed via API Gateway
- Service-to-service JWT required
- Only Payment Service is authorized to call fraud scoring

### Data Privacy
- IP addresses are pseudonymized after 30 days (GDPR)
- Device fingerprints are hashed — not linked to PII in the scoring DB
- Fraud assessments containing user behavior are access-controlled to fraud analysts and support

### Fail-Open vs Fail-Closed
- If the Fraud Scoring Service is unavailable: Payment Service logs the miss, approves with a `fraud_check_skipped: true` flag
- Rationale: A 5-second fraud service outage blocking all payments is worse than approving a few fraudulent transactions. The reconciliation and post-auth ML layer catches these.
- Alert threshold: if fraud check skip rate exceeds 1% in any 1-minute window, page on-call.

### Rate Limiting on Admin API
- Rule creation/updates are admin-only with MFA
- All rule changes are logged with the admin user_id
- Rule changes require a second approval (4-eyes principle) for DECLINE rules
