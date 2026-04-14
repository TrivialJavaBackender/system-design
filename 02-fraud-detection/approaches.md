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

### Option D: Hazelcast IMDG (In-Memory Data Grid)
**How it works:** Distributed in-memory data grid. Data is automatically partitioned and replicated across nodes. Supports distributed maps, queues, and entry processors. Entry processors execute atomically on the node holding the data — no network round trip for read-modify-write.

**Pros:**
- Distributed: data is sharded across the cluster — no single Redis node bottleneck
- Entry processors allow atomic read-modify-write on a single item without locks
- Supports Near Cache (L1 local cache per JVM) — sub-microsecond reads for hot data
- Java-native: integrates well with Spring Boot microservices
- SQL querying over distributed maps

**Cons:**
- Java-only ecosystem — less useful in polyglot environments
- More complex to operate than Redis (requires JVM tuning, cluster coordination)
- Less mature tooling than Redis for time-series patterns (ZSET equivalent is manual)
- More expensive operationally than managed Redis (Elasticache)

**When to choose:** If you're a Java shop and need atomic distributed compute (not just storage). Entry processors eliminate the check-then-set race condition without Lua scripts.

**NeoBank interview recommendation:** Mention as a more Java-native alternative to Redis. In practice, Redis + Lua scripts covers the same atomic operations with less operational complexity.

---

### Option E: Apache Ignite
**How it works:** Distributed in-memory computing platform. Combines in-memory data storage with distributed SQL and compute. Data is partitioned across nodes. Supports ACID transactions across partitions (2PC internally).

**Pros:**
- ACID transactions across distributed partitions — unlike Redis
- Built-in SQL support on in-memory data (useful for complex feature queries)
- Collocated processing: compute runs where the data is, minimizing network transfer
- Tiered storage: can persist to disk (RocksDB) while serving from memory

**Cons:**
- Much more complex than Redis to operate
- Distributed ACID = 2PC overhead — latency increases under cross-partition transactions
- Heavyweight: requires significant memory and tuning
- Smaller community than Redis

**When to choose:** When you need distributed ACID transactions on in-memory data at scale — for example, if fraud detection needs to atomically update multiple user features across partitions. Niche use case.

**NeoBank interview recommendation:** Overkill for feature storage. Redis ZSET + Lua script handles the atomic update pattern. Ignite adds 2PC complexity that isn't needed here.

---

### Option F: ScyllaDB for velocity counters
**How it works:** ScyllaDB supports counters (increment/decrement operations on columns) with tunable consistency. A `counter` column type in ScyllaDB can be incremented atomically. At 10K RPS, ScyllaDB can handle velocity counter updates without contention.

**Pros:**
- Distributed: no single Redis node as a hot spot
- Persistent: counter values survive restarts without explicit persistence config
- High throughput: ScyllaDB is designed for millions of writes/s

**Cons:**
- ScyllaDB counters are eventually consistent by default — a consistency window exists
- Less expressive than Redis ZSET for sliding window queries (ScyllaDB counters are just numbers, not timestamped entries)
- Operational overhead vs Redis

**When to choose:** At scale beyond Redis capacity (>1M users active simultaneously with high write rates). For NeoBank's scale, Redis is sufficient.

**NeoBank interview recommendation:** A valid alternative at extreme scale. For 10K RPS, Redis handles it comfortably. Mention ScyllaDB counters if asked "how would you scale beyond Redis?"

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

## Decision 6a: Rule and Model Configuration Cache

### Option A: Redis cache with write-through (Recommended)
**How it works:** Fraud rules stored in PostgreSQL. On rule change: write to DB, immediately update Redis. Service reads rules from Redis on startup and caches locally. Redis TTL = 5 minutes as safety net.

**NeoBank interview recommendation:** Write-through ensures rule changes propagate within seconds. The Redis TTL is a fallback, not the primary freshness mechanism.

---

### Option B: Hazelcast Near Cache for rule configuration
**How it works:** Rules stored in a Hazelcast distributed map. Each Fraud Service JVM has a Near Cache copy. On rule update, Hazelcast sends invalidation to all Near Cache holders automatically. Rules are served from JVM memory (sub-microsecond) with guaranteed consistency.

**Pros:** True consistency: Hazelcast invalidation is synchronous — rule changes propagate in <10ms to all instances. No TTL-based staleness.
**Cons:** Hazelcast cluster to operate. JVM-only.

**NeoBank interview recommendation:** The invalidation guarantee is a real advantage over TTL-based Redis for fraud rules (a rule update that doesn't take effect for 5 minutes could allow fraud). Mention this trade-off explicitly.

---

### Option C: Apache Ignite as the feature store + rule cache
**How it works:** Apache Ignite serves both as the real-time feature store (velocity counters in distributed memory) and the rule configuration cache. SQL queries over in-memory data for complex rule evaluation.

**Pros:** One system for features + rules. SQL rule evaluation: `SELECT rule_id FROM rules WHERE user.country = 'RU' AND tx.amount > 1000 AND user.tx_count_1h > 5` runs in-memory with sub-millisecond latency.
**Cons:** Significant operational complexity. JVM-only. Ignite's distributed SQL has limitations compared to PostgreSQL.

**NeoBank interview recommendation:** Interesting for complex rule evaluation, but Redis ZSET + in-process rule evaluation (rule conditions evaluated in application code against Redis-fetched features) is simpler and sufficient.

---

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

---

### Option C: Apache Pulsar for fraud events
**How it works:** Fraud assessment events published to Pulsar topics. Consumer groups for case management, analytics, and model training pipelines can each read independently and replay from any offset.

**Pros:**
- Multiple independent consumers replaying from different offsets (training pipeline needs last 30 days; analytics needs last 7 days)
- Tiered storage: old fraud events automatically moved to S3 — useful since chargeback labels can arrive 120 days later
- Delayed delivery: schedule a re-assessment event 24 hours after a REVIEW decision

**Cons:** Complex to operate (brokers + BookKeeper). Overkill if SQS handles the fan-out.

**When to choose:** If the ML training pipeline needs to replay 30 days of fraud assessment events and the analytics team needs to replay independently. Pulsar's multiple consumer groups with replay is cleaner than SQS for this.

**NeoBank interview recommendation:** Mention when the ML team needs replay semantics. Otherwise SQS for the primary event bus.

---

### Option D: Redis Streams for real-time fraud event bus
**How it works:** Payment service writes `XADD fraud:events * payment_id pay_123 amount 5000 ...` to a Redis Stream. Fraud service consumer group reads with `XREADGROUP`. Case management service reads the same stream via a separate consumer group.

**Pros:** Already in your infrastructure (Redis is the feature store). Zero additional broker to operate. Sub-millisecond event delivery.
**Cons:** Memory-limited — events must be trimmed. Not suitable for replay of months of history.

**NeoBank interview recommendation:** Good for the real-time fraud signal pipeline (payment → fraud scoring → case creation). Not for long-term event replay.

---

## Decision 7: Case Management Database

### Option A: PostgreSQL (Recommended)
**How it works:** `fraud_cases` table with case status, assigned analyst, resolution, and links to fraud assessments and original transactions.

**Pros:** ACID transactions for case status updates. Relational queries (e.g., "all open cases assigned to analyst X, ordered by amount"). Familiar tooling for support teams.

**NeoBank interview recommendation:** Right answer for case management. Case data is relational and requires ACID.

---

### Option B: MongoDB
**How it works:** Each fraud case stored as a document. Case history (notes, status changes, evidence) stored as nested arrays within the document. Flexible schema accommodates different fraud types (card fraud vs account takeover) with different evidence structures.

**Pros:**
- Flexible schema: card fraud cases have different evidence fields than account takeover cases — MongoDB handles this without NULL columns
- Rich document queries: query cases by nested evidence fields
- Native array operations: push new timeline entries without separate JOIN table

**Cons:**
- Multi-document transactions needed for atomic case + assessment updates (adds overhead)
- Joins replaced by application-level lookups
- Less familiar to most financial engineering teams

**When to choose:** If fraud case documents have highly variable schemas across fraud types, and the volume of schema variations makes relational modeling awkward (many nullable columns or complex inheritance).

**NeoBank interview recommendation:** Acceptable alternative to PostgreSQL for case management. PostgreSQL with JSONB for the evidence field gives you the same flexibility without the operational overhead of a separate database.
