# Limits & Risk Control — Architecture

## Functional Requirements

- Enforce daily, weekly, and monthly spend limits per user
- Enforce velocity limits (N transactions per hour)
- Enforce card-level limits (separate from user-level)
- Hierarchy: global platform limits → user limits → card limits (most restrictive wins)
- Admins can configure platform-level limits
- Users can set card limits within their user limit allowance
- Limit changes take effect immediately
- Every limit check is logged for audit

## Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Peak RPS (limit checks) | 10,000 |
| Limit check P99 latency | < 20ms |
| Availability | 99.99% (in payment authorization path) |
| Counter precision | Exact (not approximate) |
| Limit change propagation | < 5 seconds |
| Counter TTL | Rolling 24h / midnight reset (configurable per limit type) |
| Audit log retention | 7 years |

## High-Level Architecture

```mermaid
graph TB
    PS["Payment Service<br/>(calls limits before auth)"]
    LS["Limits Service<br/>(check + enforce)"]
    REDIS["Redis Cluster<br/>(velocity counters, sliding windows)"]
    LDB[("Limits DB<br/>PostgreSQL<br/>(limit configs, audit log)")]
    LCACHE["Redis<br/>(limit configs cache)"]
    ADMIN["Admin API<br/>(platform limits)"]
    USER_API["User API<br/>(card limits)"]

    PS -->|sync, <20ms| LS
    LS --> REDIS
    LS --> LCACHE
    LCACHE -.loads from.-> LDB
    LS --> LDB
    ADMIN --> LDB
    USER_API --> LDB
    USER_API -.invalidates.-> LCACHE
```

## Component Breakdown

### Limits Service
**Responsibility:** Single service handling limit checks and increments. Stateless — all state in Redis and PostgreSQL. Horizontally scalable.
**Why one service:** Limit logic is cohesive — hierarchy resolution, sliding window check, atomic increment. Splitting adds network hops without benefit.

### Redis Cluster (Velocity Counters)
**Responsibility:** Stores sliding window counters per user/card/limit type. Sub-millisecond reads and writes. Atomic Lua scripts for check-and-increment.

### Redis (Limit Configs Cache)
**Responsibility:** Caches limit configuration per user/card loaded from PostgreSQL. TTL = 60 seconds. Avoids DB query on every limit check.

### PostgreSQL (Limits DB)
**Responsibility:** Source of truth for limit configurations. Audit log for every limit check and enforcement. Limit change history.

## Data Models

### limit_configs table (source of truth for limits)
```sql
CREATE TABLE limit_configs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scope           VARCHAR(20) NOT NULL,  -- GLOBAL, USER, CARD
    scope_id        UUID,                  -- NULL for GLOBAL, user_id for USER, card_id for CARD
    limit_type      VARCHAR(30) NOT NULL,
    -- DAILY_SPEND, WEEKLY_SPEND, MONTHLY_SPEND,
    -- HOURLY_TX_COUNT, DAILY_TX_COUNT,
    -- SINGLE_TX_AMOUNT
    amount          BIGINT,                -- NULL for count limits
    count           INTEGER,               -- NULL for amount limits
    currency        CHAR(3),               -- for amount limits
    window_type     VARCHAR(20) NOT NULL,  -- ROLLING, CALENDAR
    -- ROLLING: sliding window (last N hours)
    -- CALENDAR: resets at midnight UTC
    enabled         BOOLEAN NOT NULL DEFAULT TRUE,
    created_by      UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_limit_scope_type ON limit_configs(scope, scope_id, limit_type) WHERE enabled = TRUE;
```

### limit_events table (audit log)
```sql
CREATE TABLE limit_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_id      UUID NOT NULL,
    user_id         UUID NOT NULL,
    card_id         UUID,
    limit_config_id UUID NOT NULL REFERENCES limit_configs(id),
    check_result    VARCHAR(20) NOT NULL,  -- APPROVED, DECLINED, SKIPPED
    current_usage   BIGINT NOT NULL,       -- usage before this transaction
    limit_value     BIGINT NOT NULL,       -- the limit that was checked
    transaction_amount BIGINT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_limit_events_user ON limit_events(user_id, created_at DESC);
CREATE INDEX idx_limit_events_payment ON limit_events(payment_id);
```

## Redis Data Structures for Velocity Counters

```
# Sliding window — transaction COUNT (last N hours)
# Uses ZSET: score = timestamp, member = payment_id
key: limit:velocity:count:{user_id}:{window_hours}h
ops:
  ZADD key {timestamp} {payment_id}
  ZREMRANGEBYSCORE key 0 {now - window_seconds}  # trim old entries
  ZCARD key                                        # current count

# Sliding window — transaction AMOUNT (last N hours)
# Uses ZSET: score = timestamp, member = {payment_id}:{amount}
key: limit:velocity:amount:{user_id}:{window_hours}h
ops:
  ZADD key {timestamp} "{payment_id}:{amount}"
  ZREMRANGEBYSCORE key 0 {now - window_seconds}
  ZRANGE key 0 -1 WITHSCORES  # get all members, extract amount from member

# Calendar window — daily spend (resets at midnight UTC)
# Uses STRING: stores cumulative spend
key: limit:daily:spend:{user_id}:{date}  (e.g., limit:daily:spend:usr_123:2024-01-15)
ops:
  INCRBY key {amount}
  EXPIRE key 86400  # 24 hours
  GET key

# Card-level counters (same pattern, different key)
key: limit:daily:spend:{card_id}:{date}
```

## API Design

### POST /internal/v1/limits/check — Check and record limit (atomic)
```
POST /internal/v1/limits/check
Authorization: Bearer {service-jwt}
Idempotency-Key: {uuid}

Request:
{
  "payment_id":   "pay_01HXYZ",
  "user_id":      "usr_01HXYZ",
  "card_id":      "card_01HXYZ",   // null for bank transfers
  "amount":       2500,
  "currency":     "GBP",
  "tx_type":      "CARD_PAYMENT"   // CARD_PAYMENT, TRANSFER, WITHDRAWAL
}

Response 200 (approved):
{
  "approved":        true,
  "checks_passed": [
    { "limit_type": "DAILY_SPEND",    "used": 47500,  "limit": 100000, "remaining": 52500 },
    { "limit_type": "HOURLY_TX_COUNT","used": 3,      "limit": 10,     "remaining": 7 }
  ]
}

Response 200 (declined):
{
  "approved":      false,
  "violated_limit": {
    "limit_type":  "DAILY_SPEND",
    "scope":       "USER",
    "used":        98500,
    "limit":       100000,
    "remaining":   1500,
    "resets_at":   "2024-01-16T00:00:00Z"
  }
}
```

### POST /internal/v1/limits/rollback — Rollback a recorded limit (if payment fails)
```
POST /internal/v1/limits/rollback
Request: { "payment_id": "pay_01HXYZ", "user_id": "usr_01HXYZ", ... }

Response 200: { "rolled_back": true }
```

### GET /v1/limits — Get user's current limits and usage
```
GET /v1/limits
Authorization: Bearer {jwt}

Response 200:
{
  "limits": [
    {
      "type":       "DAILY_SPEND",
      "limit":      100000,    // £1,000.00
      "used":       47500,     // £475.00
      "remaining":  52500,     // £525.00
      "resets_at":  "2024-01-16T00:00:00Z",
      "currency":   "GBP"
    },
    {
      "type":       "HOURLY_TX_COUNT",
      "limit":      10,
      "used":       3,
      "remaining":  7,
      "window":     "1h rolling"
    }
  ]
}
```

### PUT /v1/limits/card/{card_id} — Set card limit
```
PUT /v1/limits/card/card_01HXYZ
Authorization: Bearer {jwt}

Request:
{
  "limit_type":  "DAILY_SPEND",
  "amount":      20000,     // £200 per day on this card (must be <= user limit)
  "currency":    "GBP"
}

Response 200:
{ "limit_config_id": "lc_01HXYZ", "effective_immediately": true }
```

## Step-by-Step Limit Check Flow

```
1. Payment Service calls POST /internal/v1/limits/check {user_id, card_id, amount, payment_id}

2. Limits Service — fetch applicable limits (hierarchy: global → user → card):
   a. Load from Redis config cache:
      GET limit_config:{global}:DAILY_SPEND
      GET limit_config:{user_id}:DAILY_SPEND
      GET limit_config:{card_id}:DAILY_SPEND
   b. If cache miss → load from PostgreSQL → store in Redis with TTL=60s

3. Limits Service — for each applicable limit, run atomic Redis Lua check+increment:

   -- Atomic Lua script (runs as single Redis operation):
   local key = KEYS[1]          -- e.g., "limit:daily:spend:usr_123:2024-01-15"
   local limit = tonumber(ARGV[1])   -- e.g., 100000 (£1,000 in pence)
   local amount = tonumber(ARGV[2])  -- e.g., 2500 (£25 in pence)
   local current = tonumber(redis.call('GET', key) or 0)
   if current + amount > limit then
     return {0, current, limit}  -- {approved, current_usage, limit}
   end
   redis.call('INCRBY', key, amount)
   redis.call('EXPIRE', key, 86400)
   return {1, current + amount, limit}

4. Limits Service — evaluate results in hierarchy order:
   - GLOBAL limit check: approved?
   - USER limit check: approved?
   - CARD limit check: approved? (if card_id present)
   If ANY fails → declined with violating limit details

5. Limits Service — log check result to limit_events table (async, non-blocking):
   INSERT INTO limit_events (payment_id, check_result, current_usage, limit_value, ...)

6. Limits Service — return result to Payment Service (<20ms elapsed)

7. If payment subsequently FAILS (e.g., bank network down):
   Payment Service calls POST /internal/v1/limits/rollback
   Limits Service: DECRBY limit:daily:spend:{user_id}:{date} {amount}
   Note: Rollback must be idempotent (check if payment_id already rolled back)
```

## Limit Change Handling

```
Scenario: User's daily limit is increased from £1,000 to £2,000 at 2 PM.
They've already spent £800 today.

Before change: remaining = £1,000 - £800 = £200
After change:  remaining = £2,000 - £800 = £1,200

Implementation:
1. Admin updates limit_configs table: SET amount = 200000 WHERE scope_id = user_id AND limit_type = DAILY_SPEND
2. Cache invalidation: DEL limit_config:{user_id}:DAILY_SPEND in Redis
3. Next limit check: cache miss → load new limit from DB (£2,000)
4. Atomic Lua script uses new limit: current (£800) + proposed_amount <= £2,000?
5. Result: more headroom available immediately

Note: The counter (current usage) doesn't change — only the limit changes.
The effective remaining = new_limit - current_counter
```

## Security

### Authorization
- Limit check endpoint is internal only (service-to-service JWT)
- Admin API for platform limits requires admin role with MFA
- User API for card limits requires user JWT + ownership check

### Anti-Abuse
- Users cannot set card limits higher than their user-level limit
- User-level limits cannot exceed global platform limits
- Rapid limit increase requests (>3 changes per hour per user) are flagged for review

### Audit Requirements
- Every limit check is logged in limit_events (PCI-DSS requirement)
- Every limit configuration change is logged with the admin/user who made it
- Limit change logs retained for 7 years

### Redis Security
- Redis password-protected and TLS encrypted
- Network-isolated (only Limits Service can connect)
- Redis key expiry enforced — no persistent unlimited counters
