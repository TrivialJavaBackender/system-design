# Payment Processing — Tradeoffs

## Decision Tables

### Database Choice

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Database for payments | PostgreSQL | Cassandra | PostgreSQL | PostgreSQL | ACID transactions required for atomic debit+credit. Cassandra's eventual consistency risks double-spend. 10K RPS is well within PostgreSQL's range. |
| Read scaling | Primary only | Read replicas | Read replicas | Read replicas | Payment history queries are read-heavy. Replicas offload reads without affecting write consistency. |
| Connection management | Direct connections | PgBouncer pool | PgBouncer | PgBouncer | PostgreSQL max connections ~500. PgBouncer multiplexes thousands of app connections onto fewer DB connections. |

---

### Consistency Model

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Balance update consistency | Strong (synchronous) | Eventual (async replication) | Strong | Strong | Eventual consistency on balances = double-spend risk. A user whose debit hasn't propagated yet can overdraw. Non-negotiable for money. |
| Payment history reads | Strong | Eventual (from replica) | Eventual (replica) | Eventual (replica) | Showing history 1 second stale is acceptable. Reduces primary DB load significantly. |
| Limit enforcement | Strong | Eventual | Strong | Strong | If limits are enforced against stale counters, a user can exceed their daily limit in a race condition. |

---

### Service Communication

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Authorization path | Sync REST | Async (SQS) | Sync REST | Sync REST | Authorization requires a synchronous answer (<300ms). Async doesn't work — you can't say "wait for a queue message" at a merchant terminal. |
| Post-auth events (notifications, fraud) | Sync REST fan-out | Async SQS | Async SQS | Async SQS | Payment success must not wait for notification delivery. SQS decouples and handles retries. |
| Async broker choice | SQS/SNS | Kafka | SQS/SNS | SQS/SNS | No need for log replay or complex consumer group management at this scale. SQS is operationally simpler and cheaper. |
| Internal service calls | REST | gRPC | REST | REST | Services are not latency-critical enough to justify gRPC schema management overhead. REST is simpler. |

---

### Distributed Transaction Strategy

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Internal transfers | DB transaction | Saga | DB transaction | DB transaction | Both accounts in same DB → single ACID transaction. No distributed coordination needed. |
| Card payments (external) | Saga orchestration | Saga choreography | Saga orchestration | Saga orchestration | Card network is external — can't include in DB transaction. Orchestration is simpler than choreography: failure paths are explicit in one place. |
| Cross-service atomicity | 2PC | Saga | Saga | Saga | 2PC is a blocking protocol with coordinator crash problems. Saga with compensation is more resilient. |

---

### Storage Pattern

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Payment state storage | CRUD + audit log | Event Sourcing | CRUD + audit log | CRUD + audit log | CRUD gives simple queryable state. Audit log satisfies compliance. Event Sourcing adds projection complexity for no additional benefit at this stage. |
| Audit trail | Separate audit table | Application log (stdout) | Separate audit table | Separate audit table | Logs can be lost, rotated, or not indexed. A DB table is queryable, persistent, and meets PCI-DSS audit requirements. |
| Reliable event publishing | Outbox pattern | Sync SQS publish in transaction | Outbox pattern | Outbox pattern | Sync SQS publish inside a DB transaction doesn't work (SQS isn't transactional). Outbox guarantees at-least-once publish by polling unpublished rows. |

---

### Idempotency Strategy

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Idempotency key source | Client-generated UUID | Server-generated | Client-generated | Client-generated | Client generates once, stores, retries with same key. Server-generated approach fails if first response is lost — client has no key to retry with. |
| Idempotency storage | DB UNIQUE constraint | Redis with TTL | DB UNIQUE constraint | DB UNIQUE constraint | DB constraint is atomic with the payment write. Redis is an additional system that can be out of sync. |
| Retry behavior on FAILED | Allow retry | Block retry | Allow retry | Allow retry | A FAILED payment means no funds moved. Safe to retry. A COMPLETED payment must not retry (double-charge). |

---

### Scaling Strategy

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Payment Service scaling | Horizontal (stateless) | Vertical | Horizontal | Horizontal | Payment Service is stateless (state in DB). Add instances behind load balancer. Linear scaling. |
| DB scaling | Vertical + replicas | Sharding | Vertical + replicas | Vertical + replicas | At 10K RPS, a well-tuned PostgreSQL with replicas handles the load. Sharding introduces cross-shard transaction complexity — only worth it at 10x current scale. |
| Hot account problem | Pessimistic lock (SELECT FOR UPDATE) | Optimistic lock + retry | Pessimistic lock | Pessimistic lock for debits | Very popular account (e.g., merchant) receives many concurrent payments. SELECT FOR UPDATE serializes them. Optimistic lock causes high retry rates under contention. |

---

## CAP Theorem Positioning

**Payment Processing = CP (Consistency + Partition Tolerance)**

- We choose **Consistency** over **Availability** during network partitions
- If the database primary is unreachable, we return 503 rather than risk serving stale balance data that could allow double-spend
- The tradeoff: brief unavailability during partition vs. risk of financial inconsistency
- In practice: multi-AZ PostgreSQL with <30 second failover means the availability window is narrow

**Where we accept Availability over Consistency:**
- Payment history reads from replicas: up to a few seconds stale is fine
- Notification delivery: eventual is fine
- Analytics and reporting: eventual is fine

---

## What Breaks Under High Load

| Component | Failure Mode | Load Trigger | Mitigation |
|-----------|-------------|-------------|------------|
| PostgreSQL primary | Connection pool exhaustion | Spike in concurrent payments | PgBouncer; reduce transaction duration; auto-VACUUM maintenance |
| Payment Service | Thread pool saturation | Downstream service slowness | Circuit breakers; timeouts; horizontal scaling |
| Wallet Service | Lock contention on hot accounts | Many concurrent payments to same merchant | Queue serialization for hot accounts; async debit batching |
| SQS | Message accumulation | Notification service down | Scale consumers; DLQ with alarm; SQS auto-scales |
| Limits Service | Redis eviction | Memory pressure | Dedicated Redis cluster; eviction policy = allkeys-lru with large key space |
| Card Network | Timeout | Network issue | Circuit breaker; retry with backoff; fallback to PENDING status |

---

## Overengineering Callouts

### What would be overengineering here and why:

1. **Event Sourcing for the payments table**
   Overengineering because: CRUD + audit log table gives the same compliance trail with 10% of the complexity. Event Sourcing requires projections, eventual read consistency, and event schema migration tooling.

2. **Kafka instead of SQS**
   Overengineering because: SQS handles the fan-out (notifications, fraud) with automatic scaling and DLQ support. Kafka requires cluster management, Zookeeper/KRaft, consumer group lag monitoring, and retention policy management. The added complexity is only justified if you need log replay or >50K msg/s.

3. **Saga choreography instead of orchestration**
   Overengineering because: Choreography distributes failure-handling logic across all services. Debugging a failed payment requires tracing events across 5 services. Orchestration keeps failure logic in one place — simpler to implement, test, and debug.

4. **CQRS with separate read/write models**
   Overengineering because: Payment history queries can be served by PostgreSQL read replicas with simple SQL. Maintaining separate read projections adds a synchronization pipeline and query-model-update lag.

5. **Cassandra for the payment ledger**
   Overengineering because: Cassandra has no multi-row transactions. You'd need application-level locking for atomic debit+credit, effectively reimplementing what PostgreSQL gives you for free.

6. **gRPC between all internal services**
   Overengineering because: The latency benefit of gRPC (< 1ms vs. ~5ms for REST) doesn't matter here — the bottleneck is DB writes and card network calls. gRPC adds proto schema management and tooling overhead.

---

## Fintech-Specific Tradeoffs

### Idempotency vs Latency
- Idempotency check adds 1 DB read per request
- Mitigation: Index on `idempotency_key`, read from replica if possible
- Trade-off: ~2ms overhead is worth the protection against double-charge

### Strong Consistency vs Availability
- Strong consistency requires synchronous replication, which adds ~5-10ms latency and risks 503 during primary failover
- For a payment system: this is the correct trade-off. Money correctness > a few seconds of unavailability.

### Outbox Pattern vs Synchronous Event Publish
- Outbox adds 1 extra table + polling process
- It guarantees events are published even if the process crashes between DB commit and SQS publish
- For financial events (payment completed, balance debited): the guarantee is worth the complexity
- For low-stakes events (user logged in): skip the outbox, publish directly

### Pessimistic vs Optimistic Locking
- Pessimistic (SELECT FOR UPDATE): higher latency, lower throughput under low contention; safe under high contention
- Optimistic (version column + retry): lower latency under low contention; retry storms under high contention
- For debit operations: use pessimistic. The cost of a retry loop on an overdraw is worse than the latency penalty.
