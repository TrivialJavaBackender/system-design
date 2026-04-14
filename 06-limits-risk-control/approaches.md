# Limits & Risk Control — Approaches

## Decision 1: Rate Limiting Algorithm

### Option A: Redis Sliding Window with ZSET (Recommended for velocity)
**How it works:** Store transaction timestamps in a Redis sorted set. On each request: remove entries older than the window, count remaining entries. If count >= limit: decline.

```redis
# Check + increment (velocity: max 10 tx per hour)
ZADD  limit:velocity:usr_123:1h {now_ms} {payment_id}
ZREMRANGEBYSCORE limit:velocity:usr_123:1h 0 {now_ms - 3600000}
ZCARD limit:velocity:usr_123:1h
# → if ZCARD > limit: DECLINE
```

**Pros:**
- Exact sliding window — no fixed-window artifacts
- ZSET natively supports time-based trimming
- Supports both count-based and amount-based limits

**Cons:**
- Memory usage: O(N) per user where N = transactions in window
- ZSET write + ZREMRANGEBYSCORE is 2 operations — not atomic without Lua script
- More complex than fixed window

**When to choose:** Velocity limits where exact sliding window is required (e.g., "max 10 tx in any 60-minute window").

**NeoBank interview recommendation:** This is the right answer for velocity checks. Mention Lua script for atomicity.

---

### Option B: Redis Fixed Window Counter (Simpler, for calendar limits)
**How it works:** Counter keyed by `{user_id}:{date}`. INCRBY adds transaction amount. EXPIRE sets TTL to midnight. Simple GET for current usage.

```redis
# Check + increment (daily spend: max £1000/day)
INCRBY limit:daily:spend:usr_123:2024-01-15 2500
EXPIRE limit:daily:spend:usr_123:2024-01-15 86400
GET    limit:daily:spend:usr_123:2024-01-15
```

**Pros:**
- Simple. One key per user per day.
- Naturally resets at midnight (TTL = time until midnight)
- O(1) memory per user per day

**Cons:**
- Fixed window artifact: a user can spend £1,000 at 11:59 PM and £1,000 at 12:01 AM (2x in 2 minutes)
- Not a sliding window — but for daily spend, this is usually acceptable

**When to choose:** Calendar-based limits (daily/weekly/monthly spend). The fixed-window artifact is acceptable for these time scales.

**NeoBank interview recommendation:** Use fixed window for daily/monthly limits (simple and correct for business requirements). Use sliding window ZSET for velocity (count per hour).

---

### Option C: Token Bucket
**How it works:** A bucket holds N tokens. Each transaction consumes 1 (or more) tokens. Tokens refill at rate R per second. If the bucket is empty: decline.

```
bucket_tokens = min(max_tokens, last_tokens + (now - last_refill) * refill_rate)
if bucket_tokens >= request_tokens:
    bucket_tokens -= request_tokens
    APPROVE
else:
    DECLINE
```

**Pros:**
- Allows short bursts (up to max_tokens)
- Smooth continuous refill — no sharp resets at window boundaries
- Works well for API rate limiting

**Cons:**
- Harder to express as "N transactions per hour" (it's about burst + sustained rate, not a hard count)
- More complex to explain to business stakeholders
- Not the standard fintech limit model

**When to choose:** API rate limiting (prevent API abuse). Not the right model for financial spend limits.

**NeoBank interview recommendation:** Token bucket is for API rate limiting. For financial transaction limits (spend per day, N tx per hour), use sliding window or fixed window. Don't conflate the two.

---

### Option D: Leaky Bucket
**How it works:** Requests enter a queue (the "bucket"). A constant drain rate processes them. If the queue is full: reject.

**Pros:** Smooths out bursts — consistent output rate.
**Cons:** Adds latency (requests wait in the bucket). More complex. Not a natural fit for financial limits.

**NeoBank interview recommendation:** Leaky bucket is for traffic shaping (output rate control), not for financial limit enforcement. Don't recommend this for limits.

---

## Decision 2: Atomic Check-and-Increment

### Problem
If the check ("is usage < limit?") and the increment ("record this transaction") are separate operations, a race condition exists: two concurrent requests both pass the check before either increments.

### Option A: Redis Lua Script (Recommended)
**How it works:** A Lua script executes atomically on a single Redis node. No other command can interleave between Lua script operations.

```lua
-- Atomic check-and-increment for daily spend
local key = KEYS[1]
local limit = tonumber(ARGV[1])
local amount = tonumber(ARGV[2])
local ttl = tonumber(ARGV[3])

local current = tonumber(redis.call('GET', key) or '0')
if current + amount > limit then
    return {0, current}  -- declined
end
redis.call('INCRBY', key, amount)
redis.call('EXPIRE', key, ttl)
return {1, current + amount}  -- approved
```

**Pros:** True atomicity. No race condition. Single round trip. No WATCH/MULTI/EXEC retry needed.
**Cons:** Lua script runs on a single Redis node — if that node fails, the script fails. (Handled by Redis Cluster).

**NeoBank interview recommendation:** This is the correct answer. Lua scripts are the standard Redis atomicity pattern.

---

### Option B: Redis MULTI/EXEC (Optimistic transaction)
**How it works:** WATCH the key. Read current value. If value unchanged (WATCH), MULTI/EXEC the check+increment as a transaction.

```redis
WATCH limit:daily:spend:usr_123:2024-01-15
current = GET limit:daily:spend:usr_123:2024-01-15
if current + amount <= limit:
    MULTI
    INCRBY limit:daily:spend:usr_123:2024-01-15 {amount}
    EXEC  # if key was modified, EXEC returns nil → retry
```

**Pros:** More familiar than Lua.
**Cons:** Requires retry loop on EXEC failure (under high contention). More complex.

**NeoBank interview recommendation:** Acceptable but Lua is simpler and more efficient. Choose Lua.

---

### Option C: PostgreSQL-based atomic check-and-increment
**How it works:** Use PostgreSQL `UPDATE ... WHERE ... RETURNING`.

```sql
UPDATE daily_limits
SET spent = spent + $amount
WHERE user_id = $user_id AND date = $date AND spent + $amount <= $limit
RETURNING spent, $limit as limit;
-- 0 rows returned = DECLINED (would exceed limit)
-- 1 row returned = APPROVED
```

**Pros:** Atomic (database transaction). SQL is readable.
**Cons:** Database round trip on every limit check. At 10K RPS, this is a significant DB load. PostgreSQL latency (~5-20ms) vs Redis (~1ms).

**NeoBank interview recommendation:** Too slow at 10K RPS. Use Redis for the hot path.

---

## Decision 3: Limit Hierarchy Enforcement

### Option A: Check all levels, most restrictive wins (Recommended)
**How it works:** Fetch global, user, and card limits. Run atomic check-and-increment for each. If any fails: decline.

**Key insight:** Check in order (global → user → card) and stop on first failure. If the global limit is hit, don't increment user or card counters.

**Rollback on failure:**
If any level fails after a previous level already incremented, roll back the previous increments. Or: check without incrementing first, then increment all in one pass if all pass.

**NeoBank interview recommendation:** Two-pass approach: (1) check all without incrementing, (2) if all pass, increment all. Avoids rollback complexity.

---

### Option B: Compute effective limit as minimum of all levels
**How it works:** Effective daily limit = MIN(global_limit, user_limit, card_limit). Apply one check against the effective limit.

**Cons:** Doesn't give correct usage information to the user. If a card limit is £200 and user limit is £1,000, user usage vs user limit is different from card usage vs card limit. Need separate counters anyway for display.

**NeoBank interview recommendation:** Always use separate counters per level. The minimum-limit approach loses audit granularity.

---

## Decision 4: Limit Storage and Caching

### Option A: PostgreSQL + Redis cache (Recommended)
**How it works:** Limit configurations stored in PostgreSQL. On limit check: read from Redis cache (TTL=60s). On limit change: invalidate cache, next request loads from DB.

**Pros:** Fast reads. Consistent configuration. Cache TTL limits stale config window to 60 seconds.
**Cons:** Up to 60 seconds delay between limit change and enforcement. Acceptable for most limit types.

**NeoBank interview recommendation:** This is the right pattern.

---

### Option B: PostgreSQL only
**How it works:** Every limit check queries PostgreSQL for configuration.

**Cons:** At 10K RPS, each check requires a configuration query. Even with a read replica, this adds 5-20ms and significant DB load.

**NeoBank interview recommendation:** Too slow. Add Redis cache.

---

## Decision 5: Limit Reset Strategy

### Option A: Calendar-based reset (midnight UTC)
**How it works:** Daily counters keyed by date (e.g., `limit:daily:spend:usr_123:2024-01-15`). New day = new key. Old key expires naturally after TTL.

**Pros:** Natural alignment with business day. Easy to understand.
**Cons:** Fixed window artifact: a user can spend their full limit at 23:59 and again at 00:01.

**When to choose:** Daily/weekly/monthly spend limits.

**NeoBank interview recommendation:** Calendar reset is the standard for spend limits. The fixed-window artifact is a known and accepted trade-off in the industry.

---

### Option B: Rolling window
**How it works:** "Daily limit" means "last 24 hours" not "today." Use ZSET sliding window.

**Pros:** No double-spend at midnight boundary.
**Cons:** More complex. Counter-intuitive to users ("I can spend £1,000 per rolling 24 hours" is confusing vs "£1,000 per day").

**NeoBank interview recommendation:** Use rolling window for velocity checks (N tx per hour). Use calendar reset for spend limits. Match the UX expectation.
