# Fraud Detection — Interview Tips

## 5 Clarifying Questions to Ask (YOU lead this)

**1. "Is fraud detection in the synchronous authorization path, or can it be async — e.g., post-authorization review?"**
Why: Real-time blocking requires <100ms. If async is acceptable, you have more freedom (richer features, more complex models, no tight latency budget). Almost always it's real-time for card payments — confirm this.

**2. "What fraud patterns are most common — velocity attacks, geographic anomalies, card-not-present fraud, account takeover?"**
Why: Drives rule design. Velocity → sliding window counters in Redis. Geographic → country mismatch rules. Account takeover → device fingerprinting. You'll design for the most common first.

**3. "What's the false positive tolerance — how many legitimate users can we afford to block per day before it becomes a business problem?"**
Why: Sets the threshold sensitivity. A 0.1% false positive rate at 1M daily transactions = 1,000 frustrated users. This drives whether you use a 2-tier (approve/decline) or 3-tier (approve/review/decline) model.

**4. "Do we have an existing labeled dataset of confirmed fraud, or are we starting fresh?"**
Why: If no labeled data → rule engine only (ML requires labels). If yes → you can mention ML as a second layer. This dramatically changes the architecture.

**5. "Is there a manual review team for borderline cases, or does everything need to be auto-decisioned?"**
Why: If no review team → binary decisions, need high confidence. If review team exists → REVIEW tier is valuable, reduces false positives.

---

## User Stories to Map Before Designing

**Story 1: Legitimate user, normal transaction**
> Sarah pays her usual coffee shop with her NeoBank card. She's done it 50 times before, same device, same country. Score should be low. Approved in <2 seconds.

**Story 2: Legitimate user traveling abroad**
> Mark is on holiday in Spain. First transaction from Spain on his NeoBank card. Potentially suspicious (new country) but he checked in to his flight using NeoBank 2 days ago. System must balance suspicion with context.

**Story 3: Fraud velocity attack**
> Stolen card details are used to make 10 transactions in 15 minutes across multiple merchants. High velocity, unusual merchants, high amounts. Must be detected and blocked quickly.

**Story 4: False positive — manual resolution**
> Elena's card is blocked for suspicious activity while she's traveling. She calls support. Support agent sees the rule that fired, investigates, determines it's a false positive, unblocks the card. Elena receives a notification and makes her purchase.

**Story 5: Card-not-present fraud**
> Card details stolen from a data breach. Used for online purchases. No device match, shipping address different from billing country. Rule: new device + new country + online + high amount → REVIEW.

From these stories: when should the system err on the side of blocking? When on approving? What data is available at the time of decision?

---

## The 3 Most Likely Interviewer Questions

**Q1: "Would you use ML or a rule engine for fraud detection?"**
Strong answer: "I'd start with a rule engine, for three reasons. First, explainability: when a customer disputes a decline, we need to tell them why — 'your transaction score was 0.87' is not helpful, but 'you had 8 transactions in 1 hour from a new country' is. Second, speed: rule evaluation is sub-10ms; ML inference adds 30-100ms. Third, we need labeled training data to train an ML model, and on day one we don't have that at scale. Once the rule engine is in production generating confirmed fraud labels (via chargebacks and case management), I'd add ML as a second signal — either inline if latency allows, or async post-authorization. The rule engine stays as the primary explainable decision-maker."

**Q2: "How do you prevent the fraud service from becoming a bottleneck in the payment flow?"**
Strong answer: "Three things. First, the fraud service is stateless — I can scale it horizontally to 10x instances behind a load balancer instantly. Second, the feature fetching from Redis is done via a pipeline (one round trip for all features, ~5ms). Third, and most importantly, I implement fail-open: if the fraud service doesn't respond within 80ms, the payment is approved with a `fraud_check_skipped` flag. This means fraud service downtime never blocks payments. I set an alert if the skip rate exceeds 1% in any 60-second window, which triggers on-call and post-authorization review of approved transactions from that window."

**Q3: "How do you handle the cold start problem — no fraud history for a new user?"**
Strong answer: "New users have no transaction history, which makes velocity rules less effective and feature-based ML models unreliable. My approach: first, apply conservative limits for new accounts for the first 30 days (lower transaction limits enforced at the limits service layer). Second, rely on device and IP reputation — if the device is associated with known fraudsters from other accounts, flag it. Third, for card-not-present channels, apply stricter threshold scores. Finally, I'd use global features — if a merchant is experiencing a fraud spike across all users, that's a signal even for new users. The new-user risk is partly mitigated by the limits system, so fraud detection can focus on patterns rather than absolute velocity."

---

## Weak Answer vs Strong Answer

### Topic: Architecture for fraud detection

**Weak answer:**
> "I would use a machine learning model with Kafka streaming to score transactions in real time."

Why it's weak: ML on day 1 requires labeled data you don't have. Kafka adds streaming infrastructure without justification. No mention of latency constraints. No mention of explainability. No fallback if the ML service is slow.

**Strong answer:**
> "I'd use a rule engine as the primary scorer, for two reasons: it's fast enough (sub-10ms) and it's explainable — both regulatory requirements. Rules are stored in PostgreSQL, cached in Redis with 30-second refresh, and evaluated in-process (no extra network hop). I fetch real-time velocity features from Redis using a pipeline (one round trip). The scoring service has a fail-open policy: if it doesn't respond in 80ms, the payment is approved with a flag for post-auth review. When we have labeled fraud data from case management, I'd add an ML model as a second signal — async post-authorization, not in the hot path. That's the evolution path: rule engine now, rule engine + async ML in 6 months, rule engine + inline ML once we've validated latency."

---

### Topic: Feature freshness

**Weak answer:**
> "I'd precompute features in a batch job every hour."

Why it's weak: An hour of staleness means a burst of 15 transactions in 30 minutes is undetected until the next batch run. Fraud velocity attacks happen in minutes, not hours.

**Strong answer:**
> "Real-time feature freshness is critical for velocity-based rules. I update Redis counters synchronously as part of the transaction flow — when a payment is scored, I ZADD the timestamp to a sorted set keyed by user+window. ZREMRANGEBYSCORE trims entries older than the window. ZCARD gives the exact count. This is ~2ms overhead per transaction. For features that don't need real-time freshness (30-day merchant history, lifetime fraud score), I update them async via SQS consumer after the payment completes. The fast path has everything it needs; the slow path doesn't block authorization."

---

## Key Numbers to Memorize

| Metric | Value | Context |
|--------|-------|---------|
| Fraud scoring latency budget | < 100ms P99 | Must fit within 300ms total authorization |
| Industry fraud rate | 0.1–0.3% | Baseline expectation for fraud detection volume |
| Target false positive rate | < 0.5% | Industry benchmark for good fraud systems |
| Rule evaluation time | < 10ms | Per rule, in-process |
| Redis pipeline latency | ~2–5ms | Fetching 5-10 keys in one round trip |
| Feature store refresh | Real-time (on-write) | Velocity counters updated per transaction |
| Rules cache refresh | Every 30 seconds | Redis cache from PostgreSQL rules table |
| Chargeback window | 120 days | Time limit for dispute filing |
| Case resolution SLA | < 4 hours for high amounts | Business SLA for manual review |

---

## Fintech-Specific Gotchas

**1. Explainability is a regulatory requirement, not a nice-to-have**
In the EU (PSD2), payment service providers must be able to explain why a transaction was declined. "Our model scored it 0.91" is not sufficient. Rule-based decisions give you: "Rule HIGH_VELOCITY_1H: 8 transactions in the last hour, threshold is 5."

**2. Chargebacks are not just a financial loss — they're feedback signals**
Every chargeback is a confirmed fraud label for a transaction you previously approved. A rising chargeback rate on a specific merchant, MCC, or country is a signal to update your rules. Build the feedback loop from day one.

**3. False positives have LTV cost**
Blocking a legitimate user costs: support call (~£10-15), user frustration, potential churn. A user who experiences three false declines in a year often churns. Don't optimize purely for fraud rate — optimize for the trade-off.

**4. Adversarial users probe your rules**
If you block after 5 transactions in 1 hour, fraudsters will do 4. Use jitter in thresholds, layered rules, and ML-based behavioral scoring to make it harder to game the system. Never publish your exact thresholds.

**5. Idempotency on feature updates**
If a transaction event is processed twice (SQS at-least-once), the velocity counter must not be incremented twice. Use payment_id as a member in the Redis ZSET — ZADD is idempotent for the same member.

**6. Time zones and velocity windows**
A user making 3 transactions at 11:58 PM and 2 transactions at 12:02 AM has 5 total over a 4-minute window but only 3 in the "current hour" window if you use fixed hourly windows. Use sliding windows (ZSET-based) for accuracy.

---

## Common Overengineering Traps

| Trap | Why it's tempting | Why to avoid it |
|------|------------------|-----------------|
| Starting with ML | "More accurate!" | No labels on day 1. Requires MLOps infrastructure. Rule engine covers 80% of fraud with 5% of the complexity. |
| Apache Flink for feature computation | "Real-time streaming!" | Redis ZADD per transaction handles 10K RPS. Flink adds Kafka + cluster management for no benefit. |
| Dedicated feature store (Feast/Tecton) | "Industry standard!" | A naming convention in Redis (`tx_count:{user}:1h`) is sufficient. Dedicated feature stores are for teams with 100+ features and 5+ models. |
| Kafka for fraud events | "High throughput event streaming!" | SQS handles the fan-out to case management, analytics, and ML training. Kafka adds operational complexity with no benefit at this scale. |
| Complex ML ensemble (XGBoost + LSTM + LR) | "Best accuracy!" | Start with logistic regression or gradient boosted trees. An ensemble requires A/B infrastructure and complex failure modes. |
| Real-time model retraining | "Always fresh model!" | Online learning is vulnerable to adversarial poisoning. Weekly batch training with reviewed labels is safer. |

---

## How to Structure Your Verbal Explanation

**Minute 0–2:** Decompose the problem
> "Fraud detection has three sub-problems: real-time scoring during authorization, feature management (what data do we score against), and feedback (how we improve over time). Let me confirm scope and scale..."

**Minute 2–12:** Requirements
> "So: 10K RPS, <100ms for scoring, false positive rate <0.5%, with a manual review team for borderline cases. I'll start with a rule engine — I'll explain why in a moment."

**Minute 12–28:** High-level design
> "Here's the architecture. The Fraud Scoring Service sits in the payment authorization path, called synchronously. It fetches features from Redis — velocity counters, recent countries, device history — using a pipeline for one round trip. It evaluates rules loaded from a Redis cache. Rules are stored in PostgreSQL and refreshed every 30 seconds. REVIEW-tier decisions go to a case management queue via SQS. Why a rule engine over ML? Three reasons: explainability for regulatory compliance, no labeled data on day 1, and rules evaluate in <10ms. I'll mention ML as the evolution..."

**Minute 28–38:** Low-level design
> "Key data structures: Redis ZSET for sliding window velocity — ZADD the timestamp, ZREMRANGEBYSCORE to trim, ZCARD for count. Rules are JSONB in PostgreSQL: condition type, field, operator, threshold. The scoring service loads rules into memory on startup and refreshes every 30 seconds..."

**Minute 38–48:** Resilience
> "Fail-open: if the fraud service doesn't respond in 80ms, approve with a flag and alert. Scale horizontally — stateless service, add instances. Redis is the single hot dependency — use a cluster with replicas. Feedback loop: case resolution generates labeled data, weekly batch retraining of the ML layer..."
