# Currency Exchange — Approaches

## Decision 1: Rate Ingestion Pattern

### Option A: Polling (Recommended)
**How it works:** Background service polls rate provider REST APIs every 5-10 seconds. Normalizes response, computes aggregate, writes to Redis.

**Pros:**
- Simple to implement and operate
- Provider failures are handled gracefully (skip update, use cached value)
- No persistent connection management
- Works with any provider that has a REST API

**Cons:**
- Maximum staleness = polling interval (5-10 seconds)
- Extra API calls when rates haven't changed

**When to choose:** Always, as the starting point. At 5-second polling, rates are fresh enough for retail FX.

**Real-world examples:** Most retail FX services poll. ECB publishes reference rates once daily — polling is the only option.

**NeoBank interview recommendation:** This is the right answer. Simple, reliable, sufficient for retail FX.

---

### Option B: WebSocket / Streaming
**How it works:** Maintain persistent connections to provider streaming APIs. Receive tick-by-tick rate updates as they occur.

**Pros:**
- Near-real-time rate updates (milliseconds)
- Lower API call volume

**Cons:**
- Complex connection management (reconnect logic, heartbeat, backpressure)
- Provider streaming APIs have stricter SLAs and cost more
- Tick-by-tick updates are unnecessary for retail exchange — users see rates change every few seconds, not milliseconds

**When to choose:** Institutional trading or automated FX hedging at very high frequency. NOT for retail user-facing FX.

**NeoBank interview recommendation:** OVERKILL for retail FX. Polling is simpler and sufficient. Mention streaming only if the interviewer asks about HFT or institutional clients.

---

## Decision 2: Rate Aggregation Strategy

### Option A: Median of providers (Recommended)
**How it works:** Fetch rates from 3 providers. Take the median. The median ignores outliers (a single bad provider doesn't skew the rate).

**Pros:** Robust to single provider anomalies. Simple to compute.
**Cons:** Requires 3 providers for median to be meaningful.

```python
rates = [1.2841, 1.2843, 1.2839]  # from 3 providers
aggregate_rate = median(rates)      # = 1.2841
```

**NeoBank interview recommendation:** This is the right answer. Simple, robust, fair.

---

### Option B: Weighted average
**How it works:** Assign trust weights to providers based on historical accuracy. Weighted average of rates.

**Pros:** More accurate if one provider is consistently more accurate.
**Cons:** Weights need to be maintained and calibrated. One provider with high weight can skew results.

**When to choose:** When one provider is significantly more reliable than others.

**NeoBank interview recommendation:** Acceptable, but adds complexity. Median is simpler and robust. Start with median.

---

### Option C: Best bid/ask spread (primary provider with fallback)
**How it works:** Use one primary provider. Fall back to secondary if primary is unavailable.

**Pros:** Simple. No aggregation logic.
**Cons:** Single provider risk — if primary is inaccurate, you serve bad rates.

**NeoBank interview recommendation:** Acceptable for MVP. Explicitly mention the provider risk and that you'd add a second provider quickly.

---

## Decision 3: Rate Caching Strategy

### Option A: Redis with TTL (Recommended)
**How it works:** Rate Poller writes `rate:GBP:USD → 1.28410000` to Redis with TTL=60s. FX Service reads from Redis on every request. If key missing → stale alert → return 503.

**Pros:** Sub-millisecond reads. TTL provides automatic staleness detection. Simple.
**Cons:** Redis is a dependency — if Redis is down, the service fails.

```redis
SET rate:GBP:USD "1.28410000" EX 60
GET rate:GBP:USD  → "1.28410000"
```

**NeoBank interview recommendation:** This is the right answer.

---

### Option B: In-memory cache in the FX Service (L1 cache)
**How it works:** FX Service maintains a local HashMap of rates. Refreshed via background thread every 30 seconds. Can be implemented with Caffeine (Java) or similar in-process caching libraries with TTL and eviction policies.

**Pros:** Zero external dependency for reads. Sub-microsecond access.
**Cons:** If FX Service has 10 instances, each has its own in-memory cache — rates could differ between instances by up to 30 seconds. Rate divergence across instances is confusing.

**When to choose:** As an L1 tier on top of Redis (L2). Caffeine cache in the service process + Redis as the shared source of truth. L1 serves most reads (cache hit ratio ~99% for rates queried repeatedly). L1 miss → Redis. TTL of 5s on L1 means maximum 5s divergence between instances.

**NeoBank interview recommendation:** Use as L1/L2 hierarchy: Caffeine (L1, 5s TTL) → Redis (L2, 60s TTL) → Poller update. The L1 reduces Redis load by 10x.

---

### Option C: Database cache (PostgreSQL)
**How it works:** Rate Poller writes to a `current_rates` table. FX Service queries PostgreSQL on each request.

**Pros:** Persistent. Can query historical rates from same system.
**Cons:** PostgreSQL query latency (5-20ms) vs Redis sub-millisecond. With 10K RPS, this creates significant DB load.

**NeoBank interview recommendation:** WRONG for the hot path. Use PostgreSQL only for historical rates, never for current rate serving.

---

### Option D: Memcached
**How it works:** Simple distributed key-value cache. Multi-threaded architecture. No persistence. Set/get by key with TTL. Simpler than Redis.

**Pros:**
- Simpler than Redis — fewer features, but that means fewer failure modes
- Multi-threaded: can utilize all CPU cores (Redis is single-threaded per shard)
- Very high throughput for simple get/set workloads
- Lower memory overhead than Redis for simple string values

**Cons:**
- No data structures (no ZSET, no sorted sets, no Lua scripting)
- No persistence — all data lost on restart
- No replication built-in — must use a proxy (mcrouter) for HA
- No pub/sub or streams

**When to choose:** If all you need is key-value get/set for rate caching and you don't need Redis data structures elsewhere. Rate caching is a perfect Memcached use case — it's just `SET rate:GBP:USD "1.284" EX 60`.

**NeoBank interview recommendation:** Valid for the rate cache specifically. If you're already using Redis (for other features), stick with Redis. No reason to operate two cache systems.

---

### Option E: Hazelcast (write-through caching pattern)
**How it works:** Hazelcast sits between the FX Service and the database. FX Service reads from Hazelcast distributed map. On cache miss, Hazelcast's MapLoader fetches from DB and populates the cache. On write, MapStore writes through to DB synchronously.

**Pros:**
- Write-through pattern built-in: every cache write is simultaneously written to the DB
- No cache invalidation bugs — DB and cache are always in sync
- Distributed: no single node bottleneck

**Cons:**
- Write-through adds latency to writes (must wait for DB write)
- More complex to operate than Redis
- Hazelcast MapLoader/MapStore requires configuration

**When to choose:** When cache consistency is critical. For FX rates, write-through is appropriate — you want every rate update to be in both cache and DB.

**NeoBank interview recommendation:** The write-through pattern is the right mental model for rate caching (poller writes to Redis AND DB atomically). Hazelcast operationalizes this pattern, but you can implement it just as well in application code with Redis.

---

## Decision 4: Rate Precision — Floating Point vs Fixed Point

### Option A: NUMERIC / BigDecimal (Required — not optional)
**How it works:** Store rates as NUMERIC(19,8) in PostgreSQL. Use BigDecimal in application code. Never convert to double/float for calculations.

**Why required:**
```java
// WRONG — floating point arithmetic
double rate = 1.28410000;
double result = 10000 * rate;  // might be 12840.999999... or 12841.00000001

// CORRECT — BigDecimal
BigDecimal rate = new BigDecimal("1.28410000");
BigDecimal result = new BigDecimal("10000").multiply(rate)
    .setScale(0, RoundingMode.HALF_UP);  // 12841
```

**The error accumulates:** At 10M daily transactions, a floating-point rounding error of £0.001 per transaction = £10,000 daily discrepancy.

**NeoBank interview recommendation:** This is a non-negotiable fintech gotcha. Mentioning it proactively shows senior-level awareness.

---

### Option B: Float/Double
**How it works:** Store as FLOAT in the database. Use double in Java/Python.

**Why not:** IEEE 754 floating-point cannot exactly represent most decimal fractions. 0.1 + 0.2 ≠ 0.3 in floating-point arithmetic. At scale, these errors compound into real money discrepancies.

**NeoBank interview recommendation:** NEVER. Mentioning this as acceptable will fail the interview.

---

## Decision 5: Rate Locking Strategy

### Option A: DB-stored rate lock (Recommended)
**How it works:** When user requests a quote, insert a rate_lock row with expiry timestamp. On confirmation, UPDATE status to USED (atomic, one writer wins).

**Pros:** Durable (survives service restart). Concurrent confirmation attempts safe (one UPDATE wins). Audit trail of all quotes.
**Cons:** One DB write per quote + one per confirmation.

**NeoBank interview recommendation:** This is the right answer.

---

### Option B: Signed JWT with embedded rate
**How it works:** Return a signed JWT to the client containing the rate, amount, and expiry. On confirmation, validate signature and timestamp.

**Pros:** No DB storage. Stateless.
**Cons:** Cannot revoke (e.g., if user changes amount). Cannot prevent two concurrent uses of the same token (race condition). Harder to audit.

**When to choose:** Very low-volume or stateless scenarios. Not suitable for financial operations.

**NeoBank interview recommendation:** Too risky for financial operations. Concurrent submissions of the same token could cause double-exchange. DB-stored lock with UPDATE-based optimistic concurrency is safer.

---

## Decision 6: Historical Rate Storage

### Option A: Time-series in PostgreSQL with partitioning (Recommended)
**How it works:** `rates_history` table partitioned by month. Query historical rates by range efficiently.

**Pros:** Standard SQL. Complex queries (OHLC, averages over periods). Same tool the team already knows.
**Cons:** Table size grows over time (mitigated by partitioning and archiving old months to S3).

**NeoBank interview recommendation:** Right answer. 7 years of rates at 5-second intervals per pair × 150 pairs = manageable with partitioning.

---

### Option B: TimescaleDB
**How it works:** PostgreSQL extension for time-series data. Better compression and query performance for time-series.

**Pros:** Purpose-built for time-series. Auto-compression for old data.
**Cons:** Requires Timescale extension. Additional operational complexity.

**NeoBank interview recommendation:** Worth mentioning as a future optimization, but standard PostgreSQL with partitioning works for this use case without the additional dependency.

---

### Option C: InfluxDB or similar time-series DB
**How it works:** Dedicated time-series database.

**Pros:** Excellent write throughput. Built-in downsampling.
**Cons:** Another system to operate. Rate data is simple enough for PostgreSQL.

**NeoBank interview recommendation:** OVERENGINEERING. PostgreSQL partitioned tables handle 7 years of rate data without issues.

---

### Option D: MongoDB with time-series collections
**How it works:** MongoDB 5.0+ supports native time-series collections optimized for time-stamped data. Automatic bucketing compresses sequential time-series documents. Query by time range using `$match` with timestamps.

**Pros:**
- Native compression for time-series (2-5x storage savings vs regular collections)
- No schema migration needed — documents can have different fields per currency pair
- Aggregation pipeline supports time-based windowing

**Cons:**
- Time-series collections are append-only — cannot update past rate entries
- Less mature than PostgreSQL for complex relational queries
- OHLC queries (open/high/low/close for analytics) are more natural in SQL

**When to choose:** If you're already running MongoDB for other services and want to avoid a separate PostgreSQL instance for rate history. The storage savings are meaningful at scale (150 currency pairs × 7 years × 5-second intervals = 1.3 billion rows).

**NeoBank interview recommendation:** Reasonable alternative to PostgreSQL for rates_history specifically. If the primary DB is already PostgreSQL, stick with it.

---

### Option E: DynamoDB for current rates (key-value access)
**How it works:** Store current rates in DynamoDB with partition key = `GBP#USD`. The Rate Poller does a `PutItem` every 5 seconds. The FX Service does `GetItem` (single key lookup).

**Pros:**
- Fully managed. Single-digit millisecond reads. No cluster to operate.
- Simple access pattern: get rate by currency pair = pure key-value lookup
- DynamoDB TTL: old rate entries automatically deleted after X hours

**Cons:**
- Higher latency than Redis for simple key lookups (5-15ms vs <1ms)
- Cost: DynamoDB charges per read/write unit — at 10K RPS reads, this adds up
- No pub/sub: cannot notify services when rates change

**When to choose:** If you need rate storage to be highly durable (survives Redis restarts) and you're already on AWS with DynamoDB. Supplement with in-memory cache to reduce DynamoDB read costs.

**NeoBank interview recommendation:** Redis is faster and cheaper for this use case. DynamoDB as a backup persistence layer behind Redis is a valid pattern (write to both Redis and DynamoDB, read from Redis, fall back to DynamoDB on Redis miss).

---

## Decision 7: Rate Update Event Bus

### Option A: Redis Pub/Sub (Recommended for real-time rate push)
**How it works:** Rate Poller publishes `PUBLISH rates:update "GBP:USD:1.284100"` to a Redis channel. FX Service instances subscribe and update their local L1 cache immediately on receipt.

**Pros:** Sub-millisecond propagation. Already using Redis. No extra broker.
**Cons:** Fire-and-forget: if a subscriber is down when the message is published, it misses it (no persistence). On restart, must re-read from Redis key.

**NeoBank interview recommendation:** Good for real-time cache invalidation. Pair with the Redis key (the authoritative value) — the Pub/Sub message is just a cache-bust signal.

---

### Option B: Redis Streams for rate history
**How it works:** Rate Poller writes to a Redis Stream (`XADD rates:stream * pair GBP:USD rate 1.2841`). Consumers can replay from any point in the stream (subject to stream length trim).

**Pros:** Persistent (within memory limit). Consumers can replay missed updates on restart. Consumer groups for multiple FX Service consumers.
**Cons:** Memory-limited: at 1 update/5s across 150 pairs, retaining 24h of updates = 25,920 entries — manageable.

**NeoBank interview recommendation:** More robust than Pub/Sub for cache warming on restart. The FX Service reads from the stream on startup to populate its L1 cache.

---

### Option C: Apache Pulsar for rate distribution
**How it works:** Rate Poller publishes to a Pulsar topic per currency pair. FX Service instances subscribe. BookKeeper persistence enables replay.

**Pros:** Unlimited replay depth (tiered storage to S3). Multiple independent consumers. Delayed message delivery for rate scheduling.
**Cons:** Operational complexity of Pulsar cluster (brokers + BookKeeper) for a simple rate distribution pattern.

**NeoBank interview recommendation:** OVERENGINEERING for rate distribution. Redis Pub/Sub + Redis key covers 100% of the use case. Mention Pulsar only if asked about a more complex multi-region rate distribution architecture.
