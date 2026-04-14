# Currency Exchange / Rate Service

## What This Is

A system that provides FX (foreign exchange) rates for NeoBank's currency conversion feature, card payments in foreign currencies, and fee-free exchange. It ingests rates from multiple providers, caches them, applies NeoBank's spread markup, and locks a rate for the duration of a transaction.

## The Core Problems to Solve

### 1. Rate freshness vs latency
FX rates change constantly (tick-by-tick in forex markets). Users expect current rates. But fetching from external providers on every request adds latency and dependency. Solution: cache rates with a short TTL and refresh via background polling.

### 2. Rate volatility during transactions
A user sees a rate of £1 = $1.28. They confirm the exchange. By the time the transaction processes (2-3 seconds), the rate has moved to $1.27. Who bears the risk? Solution: rate lock — freeze the rate at quote time for a fixed window (e.g., 30 seconds).

### 3. Floating point precision
Currencies involve decimals. $1 = ¥110.23. Multiplying large amounts by complex ratios using floating-point arithmetic produces rounding errors that, at scale, add up to real money. Solution: always use integer arithmetic with precise fixed-point math (NUMERIC in SQL, BigDecimal in code).

### 4. Provider reliability
Rate providers can go down or serve stale/erroneous data. Need multiple sources and a way to detect and discard bad rates. Solution: ingest from 2-3 providers, use median/weighted average, detect anomalies.

### 5. Spread calculation
NeoBank's revenue model includes a spread on FX (the difference between the mid-market rate and what the user gets). This must be applied consistently, configurable per currency pair, and correctly calculated without floating-point errors.

## Key Numbers (memorize these)

| Metric | Value |
|--------|-------|
| NeoBank FX volume | ~$20B+ monthly |
| Number of currency pairs | ~150+ |
| Rate refresh frequency | Every 5–30 seconds |
| Rate lock duration | 15–30 seconds |
| Spread (typical) | 0.4–2% depending on currency and plan |
| Provider polling interval | Every 5–10 seconds |
| Rate cache TTL | 30–60 seconds |
| Stale rate threshold | > 2 minutes = alert + fallback |
| Price precision | 4 decimal places (standard forex) |

## Sub-processes to Decompose

1. **Rate ingestion** — polling multiple FX providers, normalizing data
2. **Rate aggregation** — combining multiple provider rates into a reference rate
3. **Spread application** — computing user-facing rate from mid-market rate + markup
4. **Rate serving** — responding to rate quote requests with sub-10ms latency
5. **Rate locking** — freezing a rate for a specific transaction for a time window
6. **Rate expiry** — releasing expired rate locks
7. **Historical rates** — storing past rates for reporting and reconciliation

## The Simplest Architecture That Works

**Poll, don't stream.** Polling external rate providers every 5-10 seconds is sufficient. Websocket connections to providers are harder to manage (reconnection logic, backpressure) for marginal benefit. At 5-second polling, rates are never more than 5 seconds stale.

**Cache in Redis.** Store the latest rate per currency pair in Redis with a TTL. All services read from Redis (sub-millisecond reads). The polling service writes to Redis. No per-request provider calls.

**Lock rates in a DB table.** When a user confirms an exchange, store the locked rate + expiry in PostgreSQL. The transaction uses the locked rate, not the current rate. Simple row with expiry timestamp.
