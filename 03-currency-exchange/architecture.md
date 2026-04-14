# Currency Exchange — Architecture

## Functional Requirements

- Users can get a current quote for any currency pair (e.g., GBP→USD)
- Users can confirm an exchange at the quoted rate (rate locked for 30 seconds)
- Rate must include NeoBank's spread markup
- System ingests rates from at least 2 external FX providers
- If a provider goes down, fallback to other provider's rate
- Historical rates stored for reconciliation and reporting
- Weekend surcharge applied (forex markets closed, higher volatility risk)

## Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Currency pairs | 150+ |
| Rate quote P99 latency | < 10ms |
| Rate freshness | < 30 seconds stale |
| Rate lock window | 30 seconds from quote |
| Provider polling interval | Every 5–10 seconds |
| Availability | 99.99% (must serve rates even when providers are slow) |
| Precision | All calculations use NUMERIC(19,8) — no floating point |
| Historical rate retention | 7 years (regulatory requirement) |

## High-Level Architecture

```mermaid
graph TB
    Client["Mobile App"]
    GW["API Gateway"]
    FXS["FX Service<br/>(quote + exchange)"]
    RP["Rate Poller<br/>(background service)"]
    RC[("Redis Rate Cache<br/>(current rates)")]
    FXDB[("PostgreSQL<br/>(rate locks, history)")]
    WS["Wallet Service<br/>(execute balance update)"]
    P1["Provider 1<br/>(e.g., Bloomberg)"]
    P2["Provider 2<br/>(e.g., Reuters/Refinitiv)"]
    P3["Provider 3<br/>(e.g., ECB rates - free)"]
    ANL["Analytics<br/>(rate history)"]

    Client --> GW
    GW --> FXS
    FXS --> RC
    FXS --> FXDB
    FXS --> WS
    RP --> P1
    RP --> P2
    RP --> P3
    RP --> RC
    RP --> FXDB
    FXDB --> ANL
```

## Component Breakdown

### FX Service
**Responsibility:** Handles user-facing FX operations. Reads current rate from Redis cache, applies spread, generates quote, stores rate lock, executes the exchange by calling Wallet Service.
**Why one service:** Rate quoting, locking, and exchange are tightly coupled. Splitting them adds inter-service coordination without benefit.

### Rate Poller
**Responsibility:** Background service that polls configured rate providers every 5-10 seconds. Normalizes responses, aggregates rates (median of providers), detects anomalies, writes to Redis and PostgreSQL history.
**Why separate:** The poller runs on its own schedule, independent of user requests. Decouples ingestion latency from serving latency.

### Redis Rate Cache
**Responsibility:** Stores current rates per currency pair. Read path for all rate quote requests.
**Why Redis:** Sub-millisecond reads. Simple GET/SET semantics. TTL-based staleness detection.

### PostgreSQL (Rate Locks + History)
**Responsibility:** Rate locks (confirmed quotes with expiry), historical rate time-series, spread configurations, provider configurations.
**Why PostgreSQL:** Rate locks require ACID (don't want two users locking the same rate slot). History needs complex queries (reporting, reconciliation).

### Wallet Service (external dependency)
**Responsibility:** Executes the actual balance transfer (debit from_currency, credit to_currency). FX Service orchestrates, Wallet executes.

## Data Models

### rates_history table (append-only)
```sql
CREATE TABLE rates_history (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    from_currency   CHAR(3) NOT NULL,
    to_currency     CHAR(3) NOT NULL,
    mid_rate        NUMERIC(19, 8) NOT NULL,  -- raw mid-market rate, no spread
    provider_1_rate NUMERIC(19, 8),
    provider_2_rate NUMERIC(19, 8),
    provider_3_rate NUMERIC(19, 8),
    source          VARCHAR(20) NOT NULL,      -- which provider won (or 'AGGREGATE')
    valid_at        TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Partition by month for efficient historical queries
CREATE INDEX idx_rates_pair_time ON rates_history(from_currency, to_currency, valid_at DESC);
```

### rate_locks table (rate quotes awaiting confirmation)
```sql
CREATE TABLE rate_locks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL,
    from_currency   CHAR(3) NOT NULL,
    to_currency     CHAR(3) NOT NULL,
    from_amount     BIGINT NOT NULL,           -- minor units
    to_amount       BIGINT NOT NULL,           -- minor units (calculated at lock time)
    mid_rate        NUMERIC(19, 8) NOT NULL,   -- mid-market rate at lock time
    spread_bps      INTEGER NOT NULL,          -- spread in basis points
    user_rate       NUMERIC(19, 8) NOT NULL,   -- rate shown to user (includes spread)
    status          VARCHAR(20) NOT NULL DEFAULT 'LOCKED',  -- LOCKED, USED, EXPIRED
    locked_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at      TIMESTAMPTZ NOT NULL,      -- locked_at + 30 seconds
    used_at         TIMESTAMPTZ
);

CREATE INDEX idx_rate_locks_user ON rate_locks(user_id, status);
CREATE INDEX idx_rate_locks_expiry ON rate_locks(expires_at) WHERE status = 'LOCKED';
```

### spread_configs table
```sql
CREATE TABLE spread_configs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    from_currency   CHAR(3) NOT NULL,
    to_currency     CHAR(3) NOT NULL,
    plan            VARCHAR(20) NOT NULL,  -- STANDARD, PLUS, PREMIUM, METAL
    spread_bps      INTEGER NOT NULL,      -- basis points (100 bps = 1%)
    weekend_extra_bps INTEGER NOT NULL DEFAULT 100,  -- extra spread on weekends
    effective_from  TIMESTAMPTZ NOT NULL,
    effective_to    TIMESTAMPTZ,           -- NULL = currently active
    created_by      UUID NOT NULL
);
```

## API Design

### GET /v1/fx/quote — Get current rate quote
```
GET /v1/fx/quote?from=GBP&to=USD&amount=10000
Authorization: Bearer {jwt}

Response 200:
{
  "from_currency":  "GBP",
  "to_currency":    "USD",
  "from_amount":    10000,       // minor units (£100.00)
  "to_amount":      12756,       // minor units ($127.56 at user rate)
  "mid_rate":       "1.28410000",  // mid-market rate
  "user_rate":      "1.27561800",  // rate after spread
  "spread_bps":     66,            // 0.66% spread
  "rate_lock_id":   "lock_01HXYZ",
  "expires_at":     "2024-01-15T10:30:30Z",  // 30 seconds from now
  "is_weekend":     false
}
```

### POST /v1/fx/exchange — Confirm exchange at locked rate
```
POST /v1/fx/exchange
Authorization: Bearer {jwt}
Idempotency-Key: {uuid}

Request:
{
  "rate_lock_id": "lock_01HXYZ",
  "from_account_id": "acc_01HXYZ"
}

Response 201:
{
  "exchange_id":   "exch_01HXYZ",
  "from_currency": "GBP",
  "to_currency":   "USD",
  "from_amount":   10000,
  "to_amount":     12756,
  "user_rate":     "1.27561800",
  "status":        "COMPLETED",
  "completed_at":  "2024-01-15T10:30:15Z"
}

Response 410 (Gone — rate lock expired):
{
  "error": "RATE_LOCK_EXPIRED",
  "message": "Your rate has expired. Please request a new quote.",
  "new_quote_url": "/v1/fx/quote?from=GBP&to=USD&amount=10000"
}
```

### GET /v1/fx/rates — Get current rates for all pairs
```
GET /v1/fx/rates?base=GBP
Authorization: Bearer {jwt}

Response 200:
{
  "base": "GBP",
  "rates": {
    "USD": "1.27561800",
    "EUR": "1.15230000",
    "JPY": "191.34000000"
  },
  "valid_until": "2024-01-15T10:31:00Z"
}
```

## Spread Calculation

```
mid_rate = aggregate rate from providers (e.g., 1.28410000 GBP/USD)
spread_bps = 66  // from spread_configs table (0.66%)

user_rate = mid_rate × (1 - spread_bps / 10000)
           = 1.28410000 × (1 - 0.0066)
           = 1.28410000 × 0.9934
           = 1.27562 (rounded to 8 decimal places)

to_amount = from_amount × user_rate
           = 10000 × 1.27562
           = 12756 pence → $127.56

// Weekend surcharge:
if is_weekend(now()):
    effective_bps = spread_bps + weekend_extra_bps  // e.g., 66 + 100 = 166 bps
```

**Critical:** All arithmetic must use `NUMERIC` (fixed-point) type, never `FLOAT` or `DOUBLE`. In Java/Kotlin: `BigDecimal`. In PostgreSQL: `NUMERIC(19,8)`.

## Step-by-Step Request Flow (Exchange)

```
1. Client calls GET /v1/fx/quote?from=GBP&to=USD&amount=10000

2. FX Service reads current rate from Redis:
   GET rate:GBP:USD → "1.28410000" (set by Rate Poller, TTL=60s)
   If key missing → rate is stale → return 503 with "Rate temporarily unavailable"

3. FX Service checks spread config:
   SELECT spread_bps FROM spread_configs
   WHERE from_currency='GBP' AND to_currency='USD'
   AND plan = user.plan AND effective_to IS NULL

4. FX Service computes user_rate and to_amount (BigDecimal arithmetic)
   Applies weekend surcharge if applicable

5. FX Service stores rate lock:
   INSERT INTO rate_locks (user_id, from_currency, to_currency,
   from_amount, to_amount, mid_rate, spread_bps, user_rate,
   expires_at = NOW() + 30 seconds)

6. FX Service returns quote to client (including rate_lock_id)

7. [User confirms within 30 seconds]

8. Client calls POST /v1/fx/exchange { rate_lock_id }

9. FX Service idempotency check (on exchange_id if provided)

10. FX Service validates rate lock:
    SELECT * FROM rate_locks
    WHERE id = $lock_id AND user_id = $user_id
    AND status = 'LOCKED' AND expires_at > NOW()
    If not found or expired → return 410 Gone

11. FX Service marks lock as USED:
    UPDATE rate_locks SET status='USED', used_at=NOW()
    WHERE id = $lock_id AND status = 'LOCKED'
    (optimistic concurrency — if 0 rows updated, lock was already used)

12. FX Service calls Wallet Service (atomic debit/credit):
    POST /internal/wallets/fx-transfer
    { user_id, from_currency, from_amount, to_currency, to_amount, rate_lock_id }

13. Wallet Service executes:
    BEGIN
    UPDATE accounts SET balance -= from_amount WHERE user_id AND currency=from
    UPDATE accounts SET balance += to_amount WHERE user_id AND currency=to
    INSERT INTO ledger_entries (...)
    COMMIT

14. FX Service returns 201 Created
```

## Security

### Rate Manipulation Prevention
- Rate lock expiry enforced server-side — client cannot modify expiry
- rate_locks.user_id checked against authenticated user — can't use another user's lock
- Spread configuration is admin-only, audit-logged

### Arithmetic Security
- All monetary calculations use BigDecimal (never float)
- Overflow checks: amounts > 10^12 (trillion minor units) rejected
- Negative amounts rejected at API and DB level (CHECK constraints)

### Provider Data Validation
- Rate change > 10% in one tick → rejected as anomaly, alert sent
- Rate change > 20% from 24-hour average → all provider rates cross-validated
- If only one provider available → accept rate but increase spread (higher volatility risk)

### Regulatory
- Historical rates stored for 7 years (regulatory requirement)
- All exchanges are audited with the exact rate used, spread applied, and timestamp
- PSD2: rates must be disclosed to users before confirmation
