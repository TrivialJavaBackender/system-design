# Fraud Detection — Approaches

## Decision 1: Scoring Engine Type

### Option A: Rule Engine (Recommended to start)
**How it works:** A set of configurable if-then rules evaluated against transaction features. Rules have conditions (e.g., `tx_count_1h > 5`), actions (DECLINE, REVIEW, FLAG), and scores. Aggregate score drives the decision.

**Pros:**
- Explainable: every decline can cite specific rules
- Fast: in-process evaluation, <10ms
- Updatable without model retraining
- Regulatory-friendly: regulators can audit rule logic
- Easy to add domain-specific rules (e.g., MCC-based blocks)

**Cons:**
- Manual rule maintenance as fraud patterns evolve
- Rules don't generalize — complex multi-dimensional fraud needs many rules
- Rule interactions can create unexpected behavior at scale

**When to choose:** Always start here. Rule engine covers 80% of fraud detection with 20% of the complexity.

**Real-world examples:** Stripe, early PayPal, Monzo's initial fraud detection all started with rule engines.

**NeoBank interview recommendation:** THIS is the right starting point. If the interviewer asks "what about ML?" — acknowledge it as the next evolution. Don't lead with ML.

---

### Option B: ML Model (As second layer, not first)
**How it works:** Trained classifier (e.g., Gradient Boosted Trees, logistic regression) takes transaction features as input, outputs a fraud probability score.

**Pros:**
- Generalizes across complex feature interactions
- Self-improving with labeled data
- Catches novel patterns rules miss

**Cons:**
- Requires labeled training data (need confirmed fraud labels first)
- Black-box — harder to explain a specific decline to a customer
- Requires feature pipeline, model registry, A/B testing, drift monitoring
- Inference time: 10–50ms for simple models, up to 200ms for deep learning

**When to choose:** After the rule engine is in production and generating labeled data (fraud / not-fraud). Use as a second signal, not a replacement.

**Real-world examples:** Stripe uses ML models as a second layer on top of rules. Google Pay, NeoBank's mature fraud system.

**NeoBank interview recommendation:** Mention as a next step after the rule engine is live. Do NOT lead with ML — it requires infrastructure (feature pipeline, training, serving) that overcomplicates the design.

---

### Option C: Hybrid (Rule Engine + ML Ensemble)
**How it works:** Rule engine score and ML score are combined (weighted average or meta-model) for the final decision.

**Pros:** Best of both worlds — explainability from rules, generalization from ML.
**Cons:** Most complex. Requires maintaining two systems. Score combination requires calibration.

**NeoBank interview recommendation:** Mention as the mature end state. Don't design this from scratch in the interview — start simple, evolve.

---

## Decision 2: Feature Store Design

### Option A: Redis with Counter Patterns (Recommended)
**How it works:** Real-time features stored as Redis data structures. Velocity counters use ZSET (sorted set) with timestamps as scores — count elements in a time window with ZRANGEBYSCORE.

**Example:**
```redis
# Add transaction to 1-hour velocity counter
ZADD tx_count:user_123:1h {current_timestamp} {payment_id}
# Trim old entries
ZREMRANGEBYSCORE tx_count:user_123:1h 0 {now - 3600}
# Count
ZCARD tx_count:user_123:1h
```

**Pros:** Sub-millisecond reads. Built-in TTL. Sliding window with ZSET is exact.
**Cons:** Memory-intensive at scale. Redis can be a single point of failure.

**When to choose:** Always, for real-time feature serving. Redis is the standard solution here.

**NeoBank interview recommendation:** This is the right answer. Use Redis ZSET for sliding window velocity, Redis SET for country/device sets, Redis STRING for simple counters.

---

### Option B: PostgreSQL + precomputed features
**How it works:** Background job computes features (e.g., tx_count_24h per user) every 5 minutes and stores in a PostgreSQL table. Fraud service reads from there.

**Pros:** Simpler to operate. Features are persistent.
**Cons:** Features are stale (up to 5 minutes). A burst of fraud in 5 minutes before the next computation is missed. Not suitable for velocity checks at <1 minute granularity.

**When to choose:** Batch features that don't need sub-minute freshness (e.g., historical avg transaction amount). NOT for velocity checks.

**NeoBank interview recommendation:** Use for historical/slow-moving features. Always supplement with Redis for real-time velocity.

---

### Option C: Apache Flink / Spark Streaming for feature computation
**How it works:** Stream processor reads payment events from Kafka, computes rolling aggregations, writes to a feature store (Redis or custom).

**Pros:** Handles high throughput. Exactly-once processing. Complex window functions.
**Cons:** Requires Kafka + Flink cluster. Huge operational overhead. Overkill at 10K RPS.

**NeoBank interview recommendation:** OVERENGINEERING. Redis with ZSET counters updated on each transaction is sufficient at 10K RPS. Mention Flink only if asked "how would you scale to 100K RPS?"

---

## Decision 3: Real-time vs Near-real-time vs Batch Scoring

### Option A: Real-time Synchronous Scoring (Recommended for card auth)
**How it works:** Fraud service is called synchronously during card authorization. Decision blocks the authorization response.

**Pros:** Fraudulent transactions are blocked before authorization. No post-hoc reversal needed.
**Cons:** Adds latency to the authorization path. System must be highly available (fail-open if unavailable).

**Latency budget:** Fraud scoring must fit within 100ms of the 300ms total authorization budget.

**NeoBank interview recommendation:** This is the right model for card payments. Design your scoring to be fast enough for this budget.

---

### Option B: Near-real-time Async Scoring
**How it works:** Payment is authorized optimistically. Fraud score computed within seconds and, if fraudulent, transaction is reversed.

**Pros:** No latency impact on authorization. Fraud service downtime doesn't block payments.
**Cons:** Money moves before fraud is detected. Reversals are costly (UX, merchant relationships). Not all reversals succeed (funds already withdrawn).

**When to choose:** For lower-risk flows (peer-to-peer small amounts) or when real-time scoring is technically infeasible.

**NeoBank interview recommendation:** Not recommended as the primary approach for card payments. Acceptable as a fallback (fail-open) strategy.

---

### Option C: Batch Scoring
**How it works:** Fraud model runs nightly. Flags suspicious accounts. Blocks them before next day's transactions.

**Pros:** Can use much richer features (full transaction history). High-accuracy models.
**Cons:** Misses fraud happening today. Not suitable for real-time card authorization.

**When to choose:** Supplementary layer for account-level risk assessment. Not for per-transaction authorization.

**NeoBank interview recommendation:** Use as a supplementary layer (daily account risk scoring), never as the primary authorization-time check.

---

## Decision 4: Handling False Positives

### Option A: Manual Review Queue with Fast Dispute Resolution (Recommended)
**How it works:** Transactions scored in REVIEW range go to a manual review queue. Support agents can mark as confirmed fraud or false positive. False positives automatically unblock the card and notify the user.

**Pros:** Low false positive rate with manual oversight. Labeled data for model improvement.
**Cons:** Support team capacity is a bottleneck. Latency from decline to reinstate is minutes to hours.

**NeoBank interview recommendation:** This is the right answer. Design the REVIEW tier explicitly, not just APPROVE/DECLINE.

---

### Option B: User self-service challenge
**How it works:** On a REVIEW decision, challenge the user with biometric authentication (Touch ID, Face ID). If challenge passes, approve the transaction.

**Pros:** Instant resolution for the user. No support ticket. Strong authentication signal.
**Cons:** Adds latency to the payment flow. Requires mobile app integration. Doesn't work if user is at an ATM.

**When to choose:** For mobile-app-initiated payments where biometric challenge is feasible.

**NeoBank interview recommendation:** Mention this as a complementary approach. Good addition to manual review, not a replacement.

---

## Decision 5: Feedback Loop Design

### Option A: Label pipeline from case management (Recommended)
**How it works:** Every confirmed fraud / false positive in the case management system generates a labeled training example. These labels are used to update rule thresholds and (if using ML) to retrain the model.

**Pros:** Clean, human-verified labels. Directly improves the system.
**Cons:** Label lag: it takes days to weeks for cases to be resolved.

**NeoBank interview recommendation:** Always include this in your design. Without feedback, the fraud system is static.

---

### Option B: Chargeback labels
**How it works:** When a chargeback is filed (120-day window), it generates a confirmed fraud label for the original transaction.

**Pros:** Authoritative signal — chargeback is confirmed fraud.
**Cons:** 120-day lag. By the time the label arrives, the fraud pattern has changed.

**When to use:** Supplementary to case management labels, not a replacement.

---

## Decision 6: Communication Pattern

### Option A: Synchronous REST for scoring, Async SQS for events (Recommended)
**How it works:** Payment Service calls Fraud Service synchronously for the APPROVE/DECLINE decision. Fraud Service publishes assessment events to SQS asynchronously for downstream consumers.

**Pros:** Simple. Decision is available immediately. Events decouple downstream consumers.
**Cons:** Fraud Service is in the critical path — must be highly available.

**NeoBank interview recommendation:** Correct. Implement fail-open: if fraud service is unavailable, approve with a flag. Alert on-call.

---

### Option B: gRPC for scoring
**How it works:** Use gRPC instead of REST for the Payment Service → Fraud Service call. Binary protocol, lower overhead.

**Pros:** Lower latency (~1-3ms less overhead). Type-safe with proto definitions.
**Cons:** Proto schema management. More complex tooling. ~95ms budget still comfortably met with REST.

**NeoBank interview recommendation:** Not worth the complexity. REST is fine for this use case. Only consider gRPC if REST latency is consistently within 10ms of the budget.
