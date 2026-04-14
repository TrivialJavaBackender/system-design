# Fraud Detection — Tradeoffs

## Decision Tables

### Scoring Engine Choice

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Primary scorer | Rule Engine | ML Model | Rule Engine | Rule Engine | Rules are explainable (regulatory requirement), updatable without retraining, and fast (<10ms). ML requires labeled training data that doesn't exist on day 1. |
| ML integration | Separate service, async | Inline with rule engine | Async post-auth | Async post-auth ML | ML inference (even 50ms) cuts into the 100ms budget. Run ML after auth to generate labels and second opinions. |
| Scoring decision tiers | Binary (approve/decline) | Three-tier (approve/review/decline) | Three-tier | Three-tier | Binary is too blunt — borderline cases need human review. REVIEW tier reduces false positive rate dramatically. |

---

### Feature Store Design

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Real-time feature serving | Redis ZSET/SET | PostgreSQL query | Redis | Redis | Sub-millisecond reads from Redis vs 5-20ms from PostgreSQL. Given a 100ms total budget, every millisecond matters. |
| Velocity window type | Exact sliding window (ZSET) | Approximate (fixed windows) | Approximate fixed window | Exact sliding window | Fraud detection accuracy matters more than a few MB of Redis memory. ZSETs with timestamp-based trimming give exact counts. |
| Feature computation | On-write (update Redis per transaction) | Pre-computed batch job | On-write | On-write | Batch jobs create stale features. A burst of 8 transactions before the next batch run would not be detected. On-write = real-time. |
| Feature storage for ML | Redis only | Redis + offline feature store (S3/BigQuery) | Redis only | Redis + offline | Online features (Redis) for serving, offline features (S3) for training. Keep both — they serve different purposes. |

---

### Latency vs Accuracy

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Scoring latency budget | 50ms | 100ms | 100ms | 100ms | 100ms leaves 200ms for other authorization steps. 50ms is an unnecessary constraint that limits feature richness. |
| Number of rules evaluated | All rules | Short-circuit on high score | All rules | Short-circuit | If fraud_score >= 80 after 3 rules, evaluating remaining 97 rules wastes time. Break early. |
| Feature set size | 5 key features | 20+ features | 5 key features | Start with 5, grow incrementally | More features = more Redis reads = more latency. Start with velocity, country, device, merchant — covers 90% of fraud patterns. |

---

### False Positive Handling

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Dispute resolution | Manual review queue | User self-service biometric challenge | Manual review | Manual review + self-service challenge | Manual review is thorough but slow (hours). Self-service is instant but only works for mobile-initiated payments. Both together cover most cases. |
| Card block on decline | Immediate block | Soft decline (allow retry) | Soft decline | Soft decline for first REVIEW | Immediately blocking a card on first suspicious transaction is too aggressive. Soft decline (decline this transaction, don't block card) is better for UX. Block only on confirmed fraud. |
| False positive feedback loop | Support ticket → manual label | Automated: if declined user re-attempts from same device, downgrade risk | Manual label | Manual label + automated signal | Automated signals are noisy. Manual labels are accurate. Use both, weight manual labels higher. |

---

### Fail-Open vs Fail-Closed

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Fraud service unavailable | Fail-open (approve all) | Fail-closed (decline all) | Fail-open | Fail-open with post-auth review | Failing closed = all payments rejected = massive revenue impact. Fraud during a brief outage (<0.1% of transactions) is recoverable. Blocking all payments is not. Post-auth ML provides a second pass. |
| Timeout threshold | 50ms | 100ms | 100ms | 80ms | 100ms is the full budget. Set timeout at 80ms to leave 20ms margin for the response path. |

---

### Communication Pattern

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Auth-time scoring | Sync REST | Sync gRPC | Sync REST | Sync REST | REST overhead is ~2-5ms vs gRPC. Given a 100ms budget with ~40ms typical scoring time, REST is fine. gRPC adds schema management complexity. |
| Post-auth events | SQS | Kafka | SQS | SQS | Fraud event fan-out (case management, analytics, ML labels) is straightforward. SQS handles it. Kafka adds complexity with no benefit. |

---

## CAP Theorem Positioning

**Fraud Detection = AP (Availability + Partition Tolerance)**

- Fraud scoring must remain available even during network partitions
- If the fraud service partitions from the rules database, it uses cached rules (stale by up to 30 seconds — acceptable)
- If the fraud service itself is unreachable, fail-open (approve) rather than block all payments
- Consistency we sacrifice: rules may be up to 30 seconds stale, feature counters may occasionally be slightly off

**Where Consistency matters:**
- Case management decisions (confirmed fraud → card block): must be strongly consistent — a false negative here means fraud continues
- Chargeback records: must be consistent for regulatory reporting

---

## What Breaks Under High Load

| Component | Failure Mode | Load Trigger | Mitigation |
|-----------|-------------|-------------|------------|
| Redis Feature Store | Eviction under memory pressure | Many concurrent transactions updating many user keys | Dedicated Redis cluster, disable eviction (maxmemory-policy noeviction), alert on memory usage >80% |
| Fraud Scoring Service | Thread pool exhaustion from slow Redis | Redis latency spike | Connection pool with timeout; circuit breaker to Redis with fallback to reduced feature set |
| Rule evaluation | Slow rules with complex regex/patterns | Rule misconfiguration | Rule complexity limit (no unbounded scans); rule timeout per evaluation (5ms) |
| Case Management | Queue backlog during high fraud wave | Fraud attack generating thousands of REVIEW decisions | Auto-scale CM consumers; prioritize by amount (higher amounts reviewed first) |
| PostgreSQL Fraud Assessments | Write throughput limit | 10K RPS all writing assessments | Async write via outbox; batch inserts; partition table by month |

---

## Overengineering Callouts

### What would be overengineering here and why:

1. **Starting with ML instead of a rule engine**
   Overengineering because: ML requires labeled training data (which you don't have on day 1), a feature pipeline, model training infrastructure, model registry, A/B testing, and drift monitoring. A rule engine gives you 80% of fraud detection with 5% of the infrastructure.

2. **Apache Flink/Spark for real-time feature computation**
   Overengineering because: Updating Redis counters synchronously in the payment flow (ZADD on each transaction) handles 10K RPS with no batch processing infrastructure. Flink adds a streaming cluster, Kafka, consumer lag monitoring, and backpressure handling for no benefit at this scale.

3. **A dedicated feature store service (Feast/Tecton)**
   Overengineering because: Redis with direct key conventions is sufficient. A dedicated feature store adds another service, SDK dependencies, and configuration management. Only worth it when you have 100+ features and multiple ML models sharing them.

4. **Exactly-once Kafka processing for fraud events**
   Overengineering because: SQS at-least-once with idempotent consumers (check if assessment already logged before inserting) is simpler and sufficient. Kafka exactly-once requires transactions across producer and consumer, adding significant complexity.

5. **Real-time model retraining on every transaction**
   Overengineering because: Online learning is complex, prone to adversarial manipulation, and requires careful validation. Weekly batch retraining with human-verified labels is more reliable and safer.

---

## Fintech-Specific Tradeoffs

### Speed vs Accuracy
- Every millisecond saved in feature fetching could allow one more rule to run
- Tradeoff: Redis pipeline (fetch all features in one round trip) saves 5-10ms vs sequential fetches
- Decision: Always use Redis pipelining for feature fetching

### False Positive Cost vs False Negative Cost
- False positive: legitimate user declined, frustrated, may churn → ~£X customer LTV risk
- False negative: fraud transaction approved → ~£Y fraud loss + chargeback fee
- For most transactions: false negative cost > false positive cost, so err on the side of approving
- For high-value transactions (>£1,000): flip the balance, err on the side of reviewing

### Rule Update Speed vs Safety
- Updating rules without testing can introduce new false positive spikes
- Mitigation: shadow mode (run new rule, log results, don't act) before enabling
- Mitigation: gradual rollout (enable for 1% of traffic first)
- Never push a DECLINE rule change directly to 100% without a shadow period
