# Limits & Risk Control — Tradeoffs

## Decision Tables

### Rate Limiting Algorithm

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Velocity limit algorithm | Sliding window (ZSET) | Fixed window (STRING counter) | Fixed window | Sliding window for velocity, fixed window for daily spend | Sliding window prevents boundary exploitation (spending 2x limit in 2 minutes across a midnight/hour boundary). Fixed window is simpler and sufficient for calendar-based limits where boundary effects are acceptable. |
| Spend limit algorithm | Fixed window (STRING INCRBY) | Sliding window (ZSET + amount sum) | Fixed window | Fixed window | Daily spend limits naturally align with calendar days. Users and business expect "daily limit resets at midnight," not "rolling 24h." Simpler with STRING INCRBY. |
| Velocity counter storage | Redis ZSET (exact) | Redis approximation (HyperLogLog) | ZSET | ZSET | Financial limits must be exact. HyperLogLog is probabilistic — an approximate "5.1 transactions" is not acceptable for a limit enforcer. |

---

### Atomicity

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Check-and-increment atomicity | Redis Lua script | Redis MULTI/EXEC + retry | Lua script | Lua script | Lua script runs atomically on a single Redis node — no retry needed. MULTI/EXEC requires WATCH and retry logic on contention. Lua is simpler and more efficient. |
| Rollback on payment failure | Explicit DECRBY rollback | No rollback (accept slight over-count) | No rollback | Explicit rollback (idempotent) | Without rollback, a failed payment permanently consumes limit headroom. Users incorrectly see "limit reached." Rollback restores the count, but must be idempotent (track rolled-back payment IDs). |
| Cross-level atomicity (global + user + card) | Two-pass (check all, then increment all) | Single pass (check+increment, rollback on failure) | Two-pass | Two-pass | Two-pass is simpler: if any level fails, no counters are incremented. Single pass requires rolling back partially-committed increments. |

---

### Limit Hierarchy

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Hierarchy enforcement order | Global first, then user, then card | Check all simultaneously | Global first | Global first | Checking global first short-circuits expensive user/card checks when the platform limit is hit. Also prevents counter inflation at lower levels when global is the bottleneck. |
| Effective limit computation | Separate counter per level | Single counter at the most restrictive level | Most restrictive only | Separate counter per level | Separate counters per level provide correct usage information for display (user's daily spend is £X of their £Y user limit, separate from the global limit). Single counter loses this visibility. |
| Card limit > user limit | Prevent via validation | Allow and enforce the user limit | Prevent | Prevent | If card limit (£500) > user limit (£200), the user limit is the binding constraint. Preventing card limit from exceeding user limit simplifies the hierarchy. |

---

### Storage and Caching

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Counter storage | Redis (in-memory) | PostgreSQL | Redis | Redis | PostgreSQL limit check at 10K RPS = 10K queries/s to a single table. Redis sub-millisecond reads + writes handle this with ease. |
| Config storage | PostgreSQL + Redis cache | Redis only | Redis cache (60s TTL) | PostgreSQL + Redis cache (60s TTL) | Redis-only risks data loss on Redis restart. PostgreSQL is the authoritative config store. Redis is a fast read cache. 60s TTL = up to 60s delay after limit change — acceptable. |
| Counter persistence | Redis with AOF/RDB persistence | In-memory only (no persistence) | In-memory | Redis with RDB snapshots | If Redis restarts without persistence, all counters reset — users get fresh limits mid-day. RDB snapshots (every 60s) limit data loss to 60 seconds. |

---

### Limit Reset

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Daily limit reset | Calendar (midnight UTC) | Rolling 24h | Calendar | Calendar | Users expect "daily limit" to mean "today." Calendar reset is simpler to understand and implement. Rolling 24h adds complexity for marginal benefit. |
| Counter key design | Include date in key (auto-expiry) | Explicit reset at midnight | Include date | Date in key | `limit:daily:spend:usr_123:2024-01-15` auto-expires after TTL. No background job needed for reset. New day = new key. |
| Weekly/monthly limits | Separate keys per week/month | Rolling N-day window | Separate keys | Separate keys (calendar week/month) | Consistent with calendar expectation. Simple key rotation. |

---

### Availability and Failure Handling

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Redis unavailable behavior | Fail-open (approve all) | Fail-closed (decline all) | Fail-open | Fail-open with alert | Fail-closed = all payments declined during Redis outage. Fail-open = no limits enforced for brief outage window. Risk: fraud may exploit the window. Mitigation: post-auth fraud check + alert on-call immediately. |
| Redis cluster vs single node | Redis Cluster | Redis Sentinel | Redis Cluster | Redis Cluster | Limits check at 10K RPS needs high availability and write distribution. Redis Cluster shards keys across nodes. Sentinel provides failover for single-master setup — adequate for lower volume. |
| Stale config cache window | 60 seconds | 5 seconds | 60 seconds | 60 seconds | 5-second TTL means 2,000 config reads/second from Redis for 10K payment RPS. 60 seconds is a reasonable trade-off: limit changes take effect within 60 seconds, and Redis cache hit rate is high. |

---

## CAP Theorem Positioning

**Limits & Risk Control = AP (Availability + Partition Tolerance)**

- Limit enforcement must remain available even during network partitions
- During partition: Redis counters may be stale (in-memory, not yet synced to disk backup)
- This is accepted: brief counter inaccuracy during a partition is less bad than all payments being declined
- Consistency we sacrifice: in a Redis Cluster partition, different shards may temporarily see different counter values

**Where we need Consistency:**
- Limit configuration changes: eventual (60-second cache TTL) is acceptable
- Audit log (limit_events): write to PostgreSQL which is strongly consistent
- Rollback operations: must be idempotent but don't require cross-system ACID

**The fail-open choice:**
- During Redis outage, we approve without limit checks — this is AP (availability over consistency)
- An on-call alert fires immediately; post-auth fraud review catches abuse
- This is the correct trade-off: brief risk exposure vs blocking all payments

---

## What Breaks Under High Load

| Component | Failure Mode | Load Trigger | Mitigation |
|-----------|-------------|-------------|------------|
| Redis Cluster | Hot key (all users on same shard) | Many users with same daily key pattern | Use key hash tags to distribute: `{date}:limit:daily:spend:{user_id}` instead of reverse |
| Lua script | Redis latency spike | Memory pressure + eviction | Dedicated Redis cluster for limits; generous memory; noeviction policy + alert |
| Config cache | Cache miss storm on deploy | All instances restart simultaneously | Stagger deployment; cache pre-warming; circuit breaker on PostgreSQL reads |
| limit_events table | Write bottleneck | 10K limit events/second | Async writes; batch inserts; partition by day; separate write replica |
| PostgreSQL config reads (cache miss) | Connection pool exhaustion | Sudden traffic spike + cache cold start | PgBouncer; read replicas for config reads; generous connection pool |

---

## Overengineering Callouts

### What would be overengineering here and why:

1. **Apache Kafka for limit events**
   Overengineering because: Limit check results are written to PostgreSQL for audit. This doesn't require a streaming log. Async writes to PostgreSQL via an in-memory queue buffer are sufficient. Kafka adds a streaming cluster for no benefit.

2. **Distributed rate limiting with Zookeeper or etcd**
   Overengineering because: Redis Lua scripts provide atomic check-and-increment within a single Redis Cluster, which is sufficient. Zookeeper adds coordination overhead and latency.

3. **Separate microservices for each limit type (daily, velocity, card)**
   Overengineering because: All limit types share the same pattern (check counter vs config, increment if pass). A single service with a well-designed abstraction handles all types. Splitting adds network hops within the already-tight 20ms budget.

4. **ML-based adaptive limits**
   Overengineering because: Dynamic limits that adjust based on user behavior are a product feature, not an infrastructure requirement. Static configurable limits with a simple hierarchy covers 100% of the use case.

5. **Real-time limit usage streaming (WebSocket push to app)**
   Overengineering because: The app polls balance and limit usage on foreground. Push updates add WebSocket connection management for marginal UX improvement. Pull on demand is simpler.

6. **Bloom filter for seen payments (deduplication)**
   Overengineering because: The limit rollback mechanism handles payment cancellation. Payment IDs in Redis ZSET already provide exact deduplication for velocity windows.

---

## Fintech-Specific Tradeoffs

### Regulatory Minimum Limits (Floors)
- Certain transactions cannot have limits set below regulatory minimums
- E.g., PSD2 requires contactless payment to work up to €50 without additional authentication
- A card limit of £1 would violate this requirement
- Design implication: limit_configs must have a regulatory minimum floor per limit type and region

### Limit Changes and In-Flight Transactions
- A limit change from £1,000 to £500 while £600 is already spent today
- The user is now technically over their new limit
- Standard approach: don't retroactively fail — just prevent further spending until the counter drops below the new limit
- Edge case: decreasing a limit mid-day should be handled gracefully (not cause negative remaining)

### Velocity Limits and False Fraud Signals
- A user traveling might legitimately make 15 transactions in 1 hour (groceries, coffee, transport, restaurant)
- Strict velocity limits cause false positives — legitimate users declined
- Mitigation: higher velocity thresholds for trusted users (long-standing accounts, strong KYC), lower for new accounts
- The limits tier design supports this: new users get STANDARD tier limits; verified users get PLUS tier limits

### Rollback Idempotency
- If the payment service retries a rollback call, the counter must not be decremented twice
- Store rolled-back payment IDs in a Redis SET: `SET rollback_done:{payment_id} 1 EX 86400`
- Before executing DECRBY: check if payment_id is in the rollback set
- If yes: skip (idempotent)
- If no: DECRBY, add to rollback set

### Counter Precision for Amount-Based Velocity
- Velocity amount windows (e.g., max £10,000 in any 1 hour) require summing amounts in the window
- ZSET stores timestamps + payment IDs, not amounts
- Solution: embed amount in the ZSET member string: `{payment_id}:{amount_in_minor_units}`
- On window evaluation: ZRANGE, parse members, sum amounts
- Alternative: maintain a separate sorted set with amount as the score (but then you can't efficiently trim by time)
