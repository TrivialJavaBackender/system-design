# Limits & Risk Control — Interview Tips

## 5 Clarifying Questions to Ask (YOU lead this)

**1. "What types of limits are in scope — daily spend, transaction velocity (N per hour), single transaction amount, or all three?"**
Why: Each limit type uses a different data structure and algorithm. Daily spend = fixed-window STRING counter. Velocity (N per hour) = sliding-window ZSET. Single TX amount = simple comparison. Knowing the types determines your Redis key design.

**2. "How many levels in the limit hierarchy — global platform limits only, or user-level and card-level as well?"**
Why: More hierarchy levels = more Redis checks per transaction. If only global limits exist, the design is much simpler. Each additional level adds ~2ms to the limit check.

**3. "Do limit changes take effect immediately or at the start of the next period?"**
Why: Immediate effect is the standard but requires cache invalidation. "Start of next period" simplifies implementation but is a worse UX. The answer drives your cache invalidation strategy.

**4. "What happens when the limits service is unavailable — fail-open (approve) or fail-closed (decline all)?"**
Why: Fail-open allows all payments during outage (risk: limit bypass). Fail-closed blocks all payments (risk: customer impact). This is a business decision that shapes your availability design.

**5. "Do we need to support multiple currencies in limits — e.g., daily spend in GBP, EUR separately, or a unified limit in a reference currency?"**
Why: Multi-currency limits require FX rate lookups at check time (to compare EUR amounts against a GBP limit). Single-currency simplification avoids real-time FX dependency in the limits path.

---

## User Stories to Map Before Designing

**Story 1: Normal daily spend**
> Alice spends £200, £50, and £100 throughout the day. Her daily limit is £500. She can see in the app: "£350 spent of £500 daily limit. £150 remaining. Resets at midnight."

**Story 2: Daily limit reached**
> Bob tries to spend £200 but has already spent £450 of his £500 daily limit. The card is declined. He gets a push: "Daily limit reached (£500). Resets at midnight." The notification includes the reset time.

**Story 3: Velocity check**
> Carol makes 9 purchases in 45 minutes. Her 10th attempt in that same hour is declined. "You've reached the maximum of 10 transactions per hour. Please try again later." She waits 10 minutes until the oldest transaction falls out of the window.

**Story 4: Card limit within user limit**
> Dave has a £2,000 user limit. He sets his card limit to £200/day to control his spending. He tries to spend £250 in one day — declined at the card limit, even though his user limit has headroom.

**Story 5: Limit increase mid-day**
> Eve has used £800 of her £1,000 daily limit. A risk admin increases her limit to £2,000 at 2 PM. Eve immediately has £1,200 remaining. Her next £300 payment succeeds without restarting the day.

---

## The 3 Most Likely Interviewer Questions

**Q1: "How do you make the limit check atomic — check and increment in one operation?"**
Strong answer: "The race condition risk is: two concurrent transactions both read the counter (say, £800 spent), both see they're under the £1,000 limit, both increment to £1,050 — exceeding the limit. The solution is a Redis Lua script, which runs atomically on a single Redis node. The script reads the current counter, checks if adding the new amount would exceed the limit, and if not, increments atomically. No other Redis command can interleave between Lua operations. Here's the script:
```lua
local current = tonumber(redis.call('GET', KEYS[1]) or '0')
if current + tonumber(ARGV[1]) > tonumber(ARGV[2]) then
    return {0, current}  -- declined
end
redis.call('INCRBY', KEYS[1], ARGV[1])
return {1, current + tonumber(ARGV[1])}  -- approved
```
This is a single round trip to Redis, zero retry logic, guaranteed atomic."

**Q2: "How do you handle the sliding window for velocity checks, and why not a fixed window?"**
Strong answer: "For velocity limits like 'max 10 transactions per hour', I use a Redis sorted set. The key is `limit:velocity:{user_id}:1h`. On each request: ZADD adds the current timestamp with payment_id as the member. ZREMRANGEBYSCORE removes entries older than 1 hour. ZCARD gives the exact count in the window. I wrap these in a Lua script for atomicity. The reason for a sliding window instead of a fixed window: with a fixed hourly window, a user can make 10 transactions at 12:59 and 10 more at 1:01 — 20 transactions in 2 minutes, none of which violate a fixed-window counter. The sliding window prevents this boundary exploitation. For daily spend limits, I use a fixed window — a fixed calendar day reset is what users expect and the boundary artifact (spending limit at 23:59 and again at 00:01) is an acceptable trade-off."

**Q3: "How does the limit hierarchy work, and what happens if a user is near their user limit but their card limit has headroom?"**
Strong answer: "I check limits in order: global platform → user → card. The most restrictive constraint that's violated determines the outcome. If the user limit is hit but the card limit has headroom, the user limit wins — declined. Here's why the order matters: I use a two-pass approach. First, I check all applicable limits without incrementing any counters. If any level fails, I return declined without touching any counters — no cleanup needed. If all pass, I increment all counters in sequence. This avoids the rollback complexity of a single-pass increment-on-the-fly approach. For the display in the app, each counter is independent — the user can see 'user limit: £800/£1,000 used, card limit: £150/£200 used' separately. The check just returns the first violated limit."

---

## Weak Answer vs Strong Answer

### Topic: Race condition in limit enforcement

**Weak answer:**
> "I'd check the current usage in the database, and if it's under the limit, proceed with the payment."

Why it's weak: "Check in DB, then proceed" is two separate operations with no atomicity guarantee. Two concurrent requests both check (both see £800 used), both determine they're under £1,000, both proceed, resulting in £1,050 used — limit exceeded. This is a classic TOCTOU (Time-of-Check-Time-of-Use) race condition.

**Strong answer:**
> "A non-atomic check-then-increment is vulnerable to race conditions — two concurrent requests can both pass the check and both increment, exceeding the limit. I solve this with a Redis Lua script, which is atomic within Redis. The script reads the current counter, compares against the limit, and if approved, atomically increments. No other Redis command can run between these operations. At 10K RPS, Redis handles this with sub-millisecond latency per operation. The Lua script is a single round trip to Redis — no retry logic needed."

---

### Topic: Limit counter reset

**Weak answer:**
> "I'd run a cron job at midnight to reset all limit counters."

Why it's weak: A cron job resetting millions of counters at exactly midnight creates a massive write spike. Also: if the cron job fails, counters aren't reset and users can't spend past midnight. The system has a single point of failure for the reset process.

**Strong answer:**
> "I use date-based keys: `limit:daily:spend:{user_id}:{date}`. The date is part of the key, so `limit:daily:spend:usr_123:2024-01-15` and `limit:daily:spend:usr_123:2024-01-16` are completely separate keys. When a new day starts, the key simply doesn't exist yet — the first transaction of the day creates it with INCRBY and sets an EXPIRE of 25 hours (one day plus buffer). The old key from the previous day expires naturally based on its TTL. No cron job. No midnight spike. No single point of failure. The reset is implicit and automatic."

---

## Key Numbers to Memorize

| Metric | Value | Context |
|--------|-------|---------|
| Limits check latency budget | < 20ms P99 | Within 300ms total auth budget |
| Redis Lua script latency | < 1ms | Per check, sub-millisecond |
| Typical checks per payment | 3–5 | Global + user + card + velocity |
| Config cache TTL | 60 seconds | Max delay after limit change |
| Calendar counter key TTL | 86400s (24h) | Plus buffer for timezone edge cases |
| Velocity ZSET TTL (1h window) | 3600s | Auto-expire velocity entries |
| Rollback idempotency window | 24 hours | After which rollback key expires |
| Limit events audit retention | 7 years | Regulatory requirement |
| Fail-open on Redis down | Yes | Alert fires immediately; post-auth review compensates |

---

## Fintech-Specific Gotchas

**1. Fixed window boundary exploitation**
With a fixed hourly window, a user can make N transactions at 12:59:59 and N more at 1:00:01 — 2N in 2 seconds. For hourly velocity limits, use a sliding window. For daily spend limits, fixed windows are acceptable (the midnight boundary is a known and accepted limitation).

**2. Rollback must be idempotent**
If a payment fails after the limit was incremented, you must roll back the counter. But if the rollback call is retried (network retry), you must not decrement twice. Track rolled-back payment IDs in Redis with a 24-hour TTL.

**3. Counter precision for amount-based velocity**
Storing "amount spent in last hour" in a sliding window requires storing each amount individually (in the ZSET member string), then summing on read. This is slightly more complex than count-based velocity. Mention this trade-off.

**4. Cross-timezone limit resets**
A user in Tokyo and a user in London both have "daily limits." Whose midnight is it? Standard: reset at UTC midnight for all users. Alternatively: reset at user's local timezone midnight. UTC is simpler and consistent. Local timezone adds complexity (requires storing user timezone, more key variations).

**5. Limit decrease when already over the new limit**
If a user has spent £800 and an admin decreases their daily limit from £1,000 to £500: their remaining is now -£300. The system must handle this gracefully — don't allow further spending, but don't cause a negative counter. Just return "limit reached" for all subsequent transactions until the counter drops below the new limit (at midnight).

**6. PSD2 Contactless Limits**
PSD2 requires contactless payments up to €50 to work without strong customer authentication (SCA). Your card limits cannot be set below this threshold for contactless without violating the regulation. The limit config must have regulatory floor enforcement.

---

## Common Overengineering Traps

| Trap | Why it's tempting | Why to avoid it |
|------|------------------|-----------------|
| Kafka for limit events | "Audit streaming!" | PostgreSQL async writes handle the audit log. Kafka adds a streaming cluster for no benefit. |
| Separate services per limit type | "Independent scaling!" | All limit types share the same Redis pattern. One service with a good abstraction handles all types. Extra services add network hops within the 20ms budget. |
| Zookeeper/etcd for distributed coordination | "Distributed locking!" | Redis Lua scripts provide atomicity. Zookeeper adds coordination overhead and latency for no benefit. |
| ML-based adaptive limits | "Personalized limits!" | Static configurable limits with a simple hierarchy cover all requirements. ML is a future product feature, not an infrastructure requirement. |
| HyperLogLog for approximate counting | "Memory efficient!" | Financial limits require exact counts. HyperLogLog is probabilistic — not acceptable for enforcing financial limits. |
| Global distributed counter | "Consistency at scale!" | Redis Cluster sharding by user key provides per-user consistency. Global counters require distributed locking across all shards — too complex. |

---

## How to Structure Your Verbal Explanation

**Minute 0–2:** Decompose the problem
> "Limits and risk control has three sub-problems: velocity enforcement (N transactions per hour), spend limit enforcement (X pounds per day), and a limit hierarchy (global → user → card). The key constraint is latency — this is in the authorization path and must complete in <20ms. Let me confirm scope..."

**Minute 2–12:** Requirements
> "Three limit types: velocity, daily spend, single-transaction max. Three hierarchy levels. Limit changes take effect immediately. Fail-open if limits service is down. <20ms P99."

**Minute 12–28:** High-level design
> "The core is Redis. For daily spend: STRING counter with a date-keyed key — INCRBY adds amount, EXPIRE sets 24h TTL, new day = new key (no cron job for reset). For velocity: ZSET sliding window — ZADD adds timestamp, ZREMRANGEBYSCORE trims old entries, ZCARD gives count. Both use a Lua script for atomic check-and-increment. Limit configs are in PostgreSQL with 60s Redis cache. The service is stateless — all state in Redis and PostgreSQL. Horizontally scalable."

**Minute 28–38:** Low-level design
> "Key data structures: `limit:daily:spend:{user_id}:{date}` for daily spend, `limit:velocity:{user_id}:1h` for hourly velocity. Atomic Lua script: read current, check current + amount <= limit, increment if yes. Config cache: `limit_config:{scope}:{scope_id}:{type}` with 60s TTL. limit_events table: audit log, every check recorded asynchronously..."

**Minute 38–48:** Resilience
> "Redis down: fail-open — approve with flag, alert on-call, post-auth review. Redis persistence: RDB snapshots every 60s limits data loss on restart. Cache invalidation: on limit change, DEL cache key — next request loads from DB. Rollback: DECRBY with idempotency tracking. Nightly reconciliation: compare PostgreSQL limit_events summaries with Redis counters for the current period..."
