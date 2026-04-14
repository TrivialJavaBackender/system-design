# Limits & Risk Control

## What This Is

A system that enforces spending, transfer, and velocity limits on user transactions in real time. Every payment goes through a limit check before authorization. The system prevents financial overexposure, regulatory violations, and fraud by enforcing configurable limits at multiple levels: global platform defaults, user-level limits, and card-level limits.

## The Core Problems to Solve

### 1. Real-time enforcement without becoming a bottleneck
Every payment passes through the limits check. At 10K RPS, the limits service must respond in <20ms or it becomes the bottleneck in the authorization path. Solution: Redis-backed counters with sub-millisecond reads.

### 2. Velocity checks — N transactions per time window
"No more than 10 transactions per hour" or "No more than £5,000 per day" — these require tracking rolling counts and sums over sliding time windows. Solution: Redis sliding window counters using sorted sets (ZSET).

### 3. Limit hierarchy — global, user, card
A global platform limit trumps a user-level limit, which trumps a card-level limit. All three must be checked, and the most restrictive applies. Solution: check in order: global → user → card.

### 4. Limit changes mid-day
If an admin increases a user's daily limit at 2 PM, does the change apply immediately, or only from the next day? Solution: new limit applies immediately for remaining capacity calculations. `remaining = new_limit - spent_today`.

### 5. Atomic check-and-increment
The check ("is the user under their limit?") and the increment ("count this transaction against their limit") must be atomic. If they're not, two concurrent transactions can both pass the check and both increment, exceeding the limit. Solution: Redis Lua script or MULTI/EXEC for atomic check-and-increment.

## Key Numbers (memorize these)

| Metric | Value |
|--------|-------|
| Peak authorization RPS | 10,000 |
| Limits check latency budget | < 20ms P99 |
| Typical limit types | Daily spend, weekly transfer, monthly, velocity (N per hour) |
| Limit hierarchy levels | Global → User → Card |
| Limit counter TTL (daily) | 24 hours (midnight reset or rolling) |
| Redis operation latency | < 1ms |
| Limit change propagation | Immediate (via cache invalidation) |

## Sub-processes to Decompose

1. **Limit check** — validate a proposed transaction against applicable limits
2. **Limit increment** — record a completed transaction against limits (atomic with check)
3. **Limit configuration** — admin and user-level limit management
4. **Limit hierarchy resolution** — determine effective limits per user/card
5. **Limit reset** — periodic reset of rolling counters (daily, weekly, monthly)
6. **Limit change handling** — propagate limit changes without inconsistency

## The Simplest Architecture That Works

**Redis with sliding window counters.** A Redis ZSET per user+limit combination stores transaction timestamps. ZCARD (count in window) or ZRANGEBYSCORE + SUM (total amount in window) gives current usage. An atomic Lua script does check + increment in one Redis operation.

**No separate rate-limiting service** is needed for most limits — the check fits within the Limits Service as a thin, fast layer. Keep it stateless (Redis is the state) and horizontally scalable.
