# Currency Exchange — Tradeoffs

## Decision Tables

### Rate Ingestion

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Ingestion method | Polling (REST, every 5s) | WebSocket streaming | Polling | Polling | Tick-by-tick streaming is unnecessary for retail FX — users see rates every few seconds anyway. Polling is simpler to implement and operate. |
| Number of providers | 1 (primary only) | 3 (with aggregation) | 2 (primary + fallback) | 3 | Single provider = single point of failure. 2 allows fallback. 3 allows median aggregation that rejects outliers. |
| Provider failure handling | Halt rate updates | Use cached rate with staleness flag | Use cached rate | Use cached rate + alert | A brief gap in rate updates is less bad than serving no rates. Alert immediately. Set a max stale threshold (2 min) before returning errors. |

---

### Rate Precision

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Arithmetic type | BigDecimal / NUMERIC | Double / FLOAT | NUMERIC | NUMERIC always | Float cannot exactly represent most decimal fractions. At 10M daily FX transactions, rounding errors accumulate into thousands of pounds of discrepancy. |
| Decimal places stored | 4 (standard forex) | 8 (extra precision) | 4 | 8 | Extra precision costs nothing. Forex convention is 4 decimal places but 8 gives margin for spread calculations and avoids rounding in intermediate steps. |
| Rounding mode | HALF_UP | FLOOR (always in NeoBank's favor) | HALF_UP | HALF_UP (toward even) | HALF_UP is fair to users. Some fintechs use FLOOR for regulatory reasons. Pick one and be consistent. |

---

### Rate Caching

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Cache backend | Redis | In-memory per instance | Redis | Redis | In-memory diverges across instances (user on instance A sees different rate than user on instance B). Redis is shared truth. |
| Cache TTL | 30 seconds | 60 seconds | 60 seconds | 60 seconds | 60s TTL with 5-10s polling means maximum staleness of 60s (if Redis write happens just before TTL expires). Acceptable for retail FX. |
| Stale rate behavior | Return last known rate | Return 503 | Return last known rate | Return 503 after 2 minutes | Under 2 minutes stale: serve with a warning. Over 2 minutes: the rate is genuinely stale and could cause significant loss — return 503. |
| Cache warming on startup | Wait for first poll | Pre-populate from DB | Pre-populate from DB | Pre-populate from DB | Service restarting should not serve zero rates. Load last known rates from `rates_history` into Redis on startup. |

---

### Rate Locking

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Rate lock mechanism | DB row with expiry | Signed JWT (stateless) | DB row | DB row | JWT cannot be revoked (user could submit same token twice in parallel). DB row with UPDATE status='USED' is atomic — only one winner. |
| Lock duration | 15 seconds | 30 seconds | 30 seconds | 30 seconds | 15 seconds is too short for slow mobile connections. 30 seconds is generous for confirmation. Beyond 30s, market risk exceeds NeoBank's spread. |
| Concurrency control | Optimistic (check-then-update) | Pessimistic (SELECT FOR UPDATE) | Optimistic | Optimistic | Rate locks are per-user-per-quote. Two concurrent confirmations of the same lock are rare. Optimistic (UPDATE WHERE status='LOCKED') is simpler and sufficient. |

---

### Spread Calculation

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Spread storage | Config table in DB | Hardcoded in service | Config table | Config table | Hardcoded requires deployment to change spread. Config table allows real-time updates (e.g., increase spread during volatile markets). |
| Weekend surcharge | Separate config field | Dynamic calculation | Separate config field | Separate config field | Forex markets close on weekends; volatility risk is higher. Weekend surcharge is standard practice. Store as extra_bps field. |
| Spread granularity | Per currency pair | Global spread | Per currency pair | Per currency pair | Some pairs (e.g., GBP/EUR) are liquid and need lower spreads. Exotic pairs (e.g., GBP/ZAR) need higher spreads. Per-pair granularity is correct. |

---

### Historical Rate Storage

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Storage format | PostgreSQL partitioned by month | InfluxDB / TimescaleDB | PostgreSQL | PostgreSQL | Standard SQL handles FX rate history fine. Partitioning by month keeps queries fast. Only migrate if time-series query complexity demands it. |
| Retention period | 2 years | 7 years | 2 years | 7 years | Regulatory requirement in most jurisdictions. Use S3/cold storage for data older than 2 years to reduce costs. |
| Write frequency | Every poll (every 5s) | Downsampled (every 1 min) | Downsampled | Downsampled to 1 min | Storing 12 writes/min × 150 pairs × 7 years = ~3.7B rows. Unnecessary granularity. 1-minute samples capture rate trends without excessive storage. |

---

## CAP Theorem Positioning

**Currency Exchange Rate Serving = AP (Availability + Partition Tolerance)**

- Rate serving must be available even if PostgreSQL is temporarily unreachable
- Redis is the primary serving layer — available independently of PostgreSQL
- Consistency we sacrifice: during a partition, rates may be up to 60 seconds stale (TTL)
- This is acceptable: 60-second stale rates are well within retail FX volatility norms

**Currency Exchange Execution = CP (Consistency + Partition Tolerance)**

- The actual balance debit/credit must be strongly consistent
- If Wallet Service is unavailable, return 503 — don't proceed with a partial exchange
- User's balance must not diverge between from_currency and to_currency

**Rate Lock = CP**
- The rate lock status (LOCKED → USED) must be consistent
- Two concurrent confirmations of the same lock must not both succeed

---

## What Breaks Under High Load

| Component | Failure Mode | Load Trigger | Mitigation |
|-----------|-------------|-------------|------------|
| Redis Rate Cache | Memory eviction under high key count | 150+ pairs + historical snapshots | Dedicated Redis cluster; generous memory allocation; eviction policy = noeviction + alert on >80% |
| FX Service | PostgreSQL rate lock write saturation | Many concurrent exchanges | Connection pooling; rate locks are per-user, so lock contention is low; read replicas for spread_configs |
| Rate Poller | Rate limit from provider | Too frequent polling | Exponential backoff on 429; multiple providers; circuit breaker per provider |
| Wallet Service | High FX exchange volume | Marketing campaign triggers mass exchange | Pre-authorize Wallet Service capacity; async exchange queue for non-urgent exchanges |
| Rate history table | Write bottleneck | High-frequency rate updates | Batch insert (buffer 60 seconds of updates, bulk insert); table partitioning |

---

## Overengineering Callouts

### What would be overengineering here and why:

1. **WebSocket streaming from rate providers**
   Overengineering because: Retail FX at 5-second polling granularity is adequate. WebSocket adds connection management, reconnection logic, and backpressure handling for a benefit users can't perceive (millisecond vs second freshness).

2. **Apache Kafka for rate distribution**
   Overengineering because: Redis pub/sub or simple polling from Redis handles rate distribution to all FX Service instances. Kafka adds an entire streaming infrastructure for what is essentially a key-value cache.

3. **TimescaleDB or InfluxDB for rate history**
   Overengineering because: PostgreSQL with monthly partitions handles 7 years of 1-minute rate samples without issues. Introducing a separate time-series database adds operational complexity for marginal query performance improvement.

4. **ML-based rate prediction**
   Overengineering because: NeoBank doesn't predict rates — it ingests and passes through market rates with a spread. Rate prediction is a different business entirely (market making / trading).

5. **Distributed rate lock with Redis**
   Overengineering because: Rate locks are per-user. A user cannot confirm their own rate lock twice simultaneously in practice. PostgreSQL UPDATE with status check is atomic and sufficient. Redis distributed locks add complexity for no benefit.

6. **Separate microservices for polling, aggregation, and spread calculation**
   Overengineering because: These are tightly coupled — aggregation and spread calculation are pure functions with no independent scaling needs. Keep them in-process within the Rate Poller and FX Service respectively.

---

## Fintech-Specific Tradeoffs

### Rate Volatility vs User Experience
- Longer rate lock window (60s) → better UX (user has time to confirm)
- Longer window → higher volatility risk NeoBank absorbs
- At 1% spread and 0.1% per-minute volatility, 30 seconds is the break-even window
- **Decision:** 30 seconds is the industry standard. Offer 15 seconds for exotic currencies.

### Spread Disclosure (Regulatory)
- PSD2 requires that the FX rate AND fees be disclosed before the user confirms
- The `user_rate` in the quote response must include all fees
- Cannot charge extra fees at confirmation time that weren't shown in the quote
- **Design implication:** Quote must be fully inclusive — no hidden markup at settlement

### Market Closure Risk (Weekend)
- Forex markets are closed Saturday and Sunday
- Monday morning open can gap significantly from Friday close
- NeoBank locks in a rate at Friday close for weekend transactions
- Weekend_extra_bps in spread_configs absorbs this risk
- **Design implication:** The poller must detect market closure and apply weekend rules

### Floating Point is Not Just a Code Bug — It's a Financial Risk
- Java double: 1.0 / 3.0 = 0.3333333333333333 (not exactly 1/3)
- For FX: user_rate = mid_rate * (1 - spread_bps/10000) — if any operand is a double, the result drifts
- Across 10M daily transactions, a 0.0001 error per transaction = £1,000 daily P&L leakage
- **Must use:** `BigDecimal` in Java, `Decimal` in Python, `NUMERIC` in SQL — everywhere, always
