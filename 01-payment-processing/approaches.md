# Payment Processing — Approaches

## Decision 1: Database Choice

### Option A: PostgreSQL (Recommended)
**How it works:** Single relational database with ACID transactions. Debit and credit happen in one atomic transaction. Read replicas for read scaling.

**Pros:**
- ACID transactions — exactly what financial operations need
- Strong consistency guaranteed
- Complex queries (joins, window functions for analytics)
- Mature ecosystem, battle-tested at financial institutions
- Handles 10K RPS writes comfortably with connection pooling (PgBouncer)

**Cons:**
- Vertical scaling has a ceiling (~50K writes/s on high-end hardware)
- Multi-region active-active is complex (Citus or Patroni needed)

**When to choose:** Almost always for payments. NeoBank-scale (10K RPS) is well within PostgreSQL's range.

**Real-world examples:** Stripe uses PostgreSQL for core payments. PayPal uses Oracle (same ACID guarantees).

**NeoBank interview recommendation:** This is the RIGHT answer. Start here. Only mention Cassandra as an option to show awareness, then explain why you're NOT choosing it.

---

### Option B: Cassandra
**How it works:** Distributed wide-column store. Highly available, linearly scalable writes. No multi-row transactions.

**Pros:**
- Handles millions of writes/s across multiple regions
- No single point of failure
- Excellent for time-series data (transaction history)

**Cons:**
- No multi-row atomic transactions — can't atomically debit + credit
- Eventual consistency by default — dangerous for money
- Cannot enforce non-negative balance without application-level locking
- Much more complex to operate

**When to choose:** If you're storing append-only transaction history at extreme scale (100M+ writes/day) AND you're OK with application-level consistency. NOT for the main payment ledger.

**NeoBank interview recommendation:** OVERENGINEERING for payment processing. Mentioning this without immediately explaining why PostgreSQL is better will lose you points.

---

### Option C: MySQL with InnoDB
**How it works:** Similar to PostgreSQL — ACID, row-level locking, transactions.

**Pros:** Familiar to many engineers, good performance.
**Cons:** Less advanced SQL features than PostgreSQL (no native JSONB, weaker window functions).

**NeoBank interview recommendation:** Acceptable but PostgreSQL is the stronger answer.

---

### Option D: CockroachDB
**How it works:** Distributed SQL database compatible with the PostgreSQL wire protocol. Automatically shards data across nodes. Multi-region active-active with serializable isolation.

**Pros:**
- Horizontal scaling with ACID guarantees (unlike Cassandra)
- Multi-region writes without application-level Saga for cross-region transfers
- PostgreSQL-compatible — minimal code change from PostgreSQL
- Automatic rebalancing and failover

**Cons:**
- Higher write latency than single-node PostgreSQL (consensus overhead, typically +5-15ms)
- More expensive to operate than managed PostgreSQL (RDS)
- Serializable isolation comes at a cost under contention
- Less mature ecosystem than PostgreSQL for fintech tooling

**When to choose:** If NeoBank expands to multiple geographic regions and needs active-active writes in EU + US + APAC without managing Patroni or Aurora Global Database. Not needed at single-region scale.

**NeoBank interview recommendation:** Worth mentioning for multi-region expansion. At current single-region scale, PostgreSQL is simpler and cheaper.

---

### Option E: ScyllaDB
**How it works:** Drop-in replacement for Cassandra, rewritten in C++. Same CQL interface but dramatically lower latency (sub-millisecond P99) and higher throughput due to shard-per-core architecture.

**Pros:**
- 10x lower latency than Cassandra at the same throughput
- Better predictability under load (no JVM GC pauses)
- Cassandra-compatible — same data model

**Cons:**
- Shares Cassandra's core limitation: no multi-row atomic transactions
- Eventual consistency by default — same double-spend risks as Cassandra
- Not suitable for the payment ledger (balance updates)

**When to choose:** Append-only audit log or transaction history at massive scale (100M+ writes/day), where you need Cassandra semantics but need the performance Cassandra can't deliver.

**NeoBank interview recommendation:** Same recommendation as Cassandra — use only for immutable history tables, never for balance updates.

---

### Option F: MongoDB
**How it works:** Document store. Stores records as BSON (JSON-like) documents. Supports multi-document transactions since v4.0.

**Pros:**
- Flexible schema — useful for payments with variable metadata (card, bank transfer, crypto have different fields)
- Multi-document ACID transactions (since v4.0)
- Horizontal sharding built-in

**Cons:**
- Default read preference is eventual consistency — must explicitly set `readConcern: "majority"` for strong reads
- Multi-document transactions are slower than single-document operations
- No native support for `CHECK (balance >= 0)` — application must enforce
- Not the natural model for relational financial data (accounts have relationships)

**When to choose:** If payment records have highly variable structure (many different payment types with different metadata). Even then, JSONB in PostgreSQL gives you the same flexibility.

**NeoBank interview recommendation:** PostgreSQL with JSONB covers the schema flexibility use case without giving up ACID. Mention MongoDB as an option, explain why PostgreSQL is chosen.

---

### Option G: DynamoDB
**How it works:** Managed key-value/document store from AWS. Single-table design with partition key + sort key. Provisioned or on-demand capacity.

**Pros:**
- Fully managed — no cluster to operate
- Scales to millions of writes/s with provisioned capacity
- Sub-millisecond reads by primary key
- Multi-region replication with Global Tables

**Cons:**
- Single-table design is counterintuitive — joins are not supported
- Transactions limited to 25 items per request (TransactWriteItems)
- No aggregate functions (SUM, COUNT) — must compute in application
- Querying by non-key attributes requires Global Secondary Indexes (expensive)
- Eventually consistent reads by default

**When to choose:** If you're all-in on AWS and need a managed NoSQL store for a specific access pattern (e.g., idempotency key lookup by primary key only). NOT for the payment ledger.

**NeoBank interview recommendation:** Good for auxiliary tables (idempotency key store, token store) where the access pattern is purely key-value. Wrong for the payment ledger.

---

## Decision 2: Consistency Model

### Option A: Strong Consistency (Recommended for money movement)
**How it works:** All reads see the latest write. Achieved via single-master DB + synchronous replication.

**Fintech implication:** If a user debits £100, any subsequent read of their balance MUST show £100 less. Eventual consistency here means a user could spend money they don't have (double-spend).

**Pros:** Correct by definition. No reconciliation needed for consistency.
**Cons:** Higher latency (synchronous replication), lower availability during network partition.

**NeoBank interview recommendation:** Non-negotiable for balance updates. Always choose strong consistency for money.

---

### Option B: Eventual Consistency (Acceptable for non-critical reads)
**How it works:** Writes propagate asynchronously. Reads from replicas may see stale data.

**Fintech implication:** Acceptable for: transaction history display, notification content, analytics dashboards. NOT acceptable for: balance checks before debiting, limit enforcement.

**When to use:** Read replicas for payment history queries. Cache for read-heavy dashboard queries.

**NeoBank interview recommendation:** Use for read replicas (history queries), never for the write path.

---

## Decision 3: Service Communication

### Option A: Synchronous REST (Recommended for authorization path)
**How it works:** Payment Service calls Wallet Service, Limits Service via HTTP. Waits for response.

**Pros:**
- Simple request/response model
- Easy to reason about failures
- Request context (user, trace ID) flows naturally

**Cons:**
- Tight temporal coupling — if Wallet Service is slow, Payment Service is slow
- Risk of cascading failures without circuit breakers

**When to choose:** For the authorization path where a response is needed before proceeding. The <300ms SLA requires knowing the answer synchronously.

**NeoBank interview recommendation:** Correct for the hot path. Add circuit breakers for external calls.

---

### Option B: Async via SQS/SNS (Recommended for non-critical downstream)
**How it works:** Payment Service publishes events to SQS. Notification Service, Fraud (post-auth), analytics consume asynchronously.

**Pros:**
- Decouples services — payment succeeds even if notification service is down
- Natural retry/DLQ for failure handling
- SQS is operationally simple vs Kafka

**Cons:**
- No immediate feedback (fire-and-forget)
- Message ordering not guaranteed (use FIFO queues if needed)

**When to choose:** For downstream side effects: notifications, fraud scoring (post-auth), analytics, reconciliation triggers.

**NeoBank interview recommendation:** SQS/SNS is the right call here. Only upgrade to Kafka if you need log compaction or >10K msg/s with multiple consumer groups replaying.

---

### Option C: Kafka
**How it works:** Distributed log. Publishers write events; multiple consumer groups can read independently and replay.

**Pros:** High throughput, log replay, strong ordering within partition.

**Cons:** Operationally complex, requires Kafka cluster management or MSK costs, overkill for simple fan-out.

**NeoBank interview recommendation:** OVERKILL for payment notifications. If an interviewer pushes back and asks "what if you needed replay?" — then say: "At that point I'd consider Kafka, but SQS with a reasonable retention period covers most cases."

---

### Option D: Apache Pulsar
**How it works:** Distributed messaging and streaming platform. Separates compute (brokers) from storage (Apache BookKeeper). Supports both queueing and streaming semantics on the same topic. Tiered storage offloads old messages to S3 automatically.

**Pros:**
- Unified queue + stream: consumers can use competing-consumer (SQS-style) or fan-out (Kafka-style) on the same topic
- Tiered storage: old messages automatically moved to S3 at near-zero cost — effectively infinite retention
- Multi-tenancy built-in: isolated namespaces per team within one cluster
- Geo-replication across regions with a simple configuration flag
- Better support for delayed message delivery than Kafka (useful for scheduled notifications)

**Cons:**
- Complex architecture: brokers + ZooKeeper + BookKeeper — three subsystems to operate
- Less mature ecosystem than Kafka
- Lower adoption than SQS/Kafka — smaller community, fewer client libraries

**When to choose:** If you need both SQS-style fan-out AND Kafka-style replay on the same event stream, and you want tiered storage. For payment events that need to be consumed by many services (notifications, fraud, analytics, reconciliation) — Pulsar handles this in one topic.

**NeoBank interview recommendation:** A legitimate Kafka alternative worth mentioning. In practice, SQS/SNS covers the fan-out + queue pattern for payments. Bring up Pulsar if asked "what else besides Kafka could you use?"

---

### Option E: Redis Streams
**How it works:** A Redis data structure (`XADD`, `XREAD`, `XACK`) that provides a persistent append-only log within Redis. Consumer groups allow multiple workers to read from the same stream. Supports message acknowledgment and redelivery of unacknowledged messages.

**Pros:**
- Already in your stack: if you're using Redis for caching, Redis Streams adds messaging with zero new infrastructure
- Sub-millisecond latency: Redis is the fastest message bus available
- Consumer groups: multiple services can consume the same stream independently
- Message persistence: messages stay in the stream until explicitly trimmed
- Simple deployment: no separate broker cluster

**Cons:**
- Data lives in Redis memory — limited by RAM (can trim old messages, but then you lose replay)
- Redis is single-threaded per shard — very high write rates can saturate a shard
- Not designed for high-throughput persistent streaming (use Kafka for millions of events/s)
- Durability depends on Redis persistence config (AOF/RDB)

**When to choose:** For low-to-medium volume event streams within a service or between a few services, where you already have Redis deployed. Example: the payment outbox table → Redis Stream → notification worker, all within the payments domain.

**NeoBank interview recommendation:** Excellent choice for inter-service communication within a bounded context where you don't want to run a separate broker. Not a replacement for SQS/Kafka at the system-wide event bus level.

---

### Option F: NATS JetStream
**How it works:** NATS is an ultra-lightweight messaging system. JetStream adds persistence, at-least-once delivery, and consumer groups on top of the core NATS pub/sub. Written in Go. Single binary.

**Pros:**
- Extremely low latency: sub-millisecond end-to-end (faster than Kafka or SQS)
- Simple to operate: single binary, no ZooKeeper, no BookKeeper
- Small footprint: can run on minimal hardware
- At-least-once delivery with acknowledgments and redelivery

**Cons:**
- Smaller ecosystem than Kafka or SQS
- Less proven at very high scale (>1M msg/s) compared to Kafka
- Limited tooling for monitoring compared to Kafka + Confluent platform
- Not available as a managed cloud service (AWS/GCP/Azure)

**When to choose:** For internal microservice communication where latency is paramount and you want simplicity. NATS JetStream shines for request/reply patterns and internal event buses.

**NeoBank interview recommendation:** Mention for the internal microservice event bus at very low latency. Not the default choice — SQS/SNS is simpler for the primary use case.

---

### Option G: Google Cloud Pub/Sub
**How it works:** Fully managed messaging service on GCP. Topics with multiple subscriptions. At-least-once delivery. Scales automatically. Dead-letter topics, message ordering per key.

**Pros:**
- Fully managed: no cluster to operate (like SQS but on GCP)
- Message ordering by ordering key (like SQS FIFO but at higher scale)
- Push subscriptions: Pub/Sub can POST messages to an HTTP endpoint
- Global: messages replicated globally automatically

**Cons:**
- GCP-only: vendor lock-in to Google Cloud
- Higher latency than SQS for simple use cases (~100ms+ vs ~1ms for SQS)
- Cost model can be surprising at high volume (all bytes in + out are billed)

**When to choose:** If you're on GCP. Functionally equivalent to SQS/SNS for the notification fan-out pattern.

**NeoBank interview recommendation:** Equivalent to SQS. Mention if the interviewer asks about GCP or multi-cloud. For AWS deployments, SQS is simpler.

---

### Option H: AWS EventBridge
**How it works:** Serverless event bus that routes events from AWS services, custom applications, or SaaS providers to targets (Lambda, SQS, Step Functions, etc.). Events are filtered by content using rule patterns.

**Pros:**
- Content-based routing without code: define rules like `{ "source": ["payment"], "detail.status": ["FAILED"] }` → route to specific SQS queue
- Integrates with 200+ AWS services and SaaS providers
- Schema registry: discover and validate event schemas

**Cons:**
- Maximum throughput: 10K events/s per bus (can request higher)
- Latency: ~100ms+ — not suitable for synchronous flows
- Rule evaluation adds latency vs direct SQS publish
- Limited DLQ configuration

**When to choose:** When you need content-based routing across many services and want zero routing code. Replace SNS + subscription filters with EventBridge rules for more expressive routing.

**NeoBank interview recommendation:** A more expressive alternative to SNS for event routing. Worth mentioning as "instead of SNS filter policies, I could use EventBridge rules for content-based routing." Not for the critical payment path.

---

## Decision 4: Distributed Transaction Strategy

### Option A: Database Transaction (Recommended for internal transfers)
**How it works:** Single PostgreSQL transaction: debit account A, credit account B, write payment record. Atomic by definition.

**Pros:** Simplest possible. No distributed coordination. Rollback is automatic.
**Cons:** Only works if both accounts are in the same database (they are, for internal NeoBank transfers).

**When to choose:** Internal NeoBank-to-NeoBank transfers. Both accounts in the same PostgreSQL instance.

**NeoBank interview recommendation:** Start here. This covers the majority of NeoBank's payment volume.

---

### Option B: Saga — Orchestration (Recommended for card payments)
**How it works:** Payment Service is the orchestrator. It calls services in sequence. On failure at any step, it sends explicit compensation calls to undo previous steps.

```
Payment Orchestrator:
1. Reserve balance (Wallet Service)    → on fail: nothing to undo
2. Check fraud (Fraud Service)         → on fail: release balance reservation
3. Call card network (Visa/MC)        → on fail: release balance reservation
4. Confirm debit (Wallet Service)     → on fail: reverse debit + notify
5. Record payment (Payment DB)        → on fail: reverse debit + notify
```

**Pros:**
- Clear compensation logic in one place (orchestrator)
- Easier to debug than choreography (single source of truth)
- Transactions can span services and external systems

**Cons:**
- Orchestrator is a potential bottleneck
- Requires idempotent compensation operations

**When to choose:** Multi-service flows where external systems (card networks) are involved.

**NeoBank interview recommendation:** Orchestration is simpler than choreography at this scale. Choose orchestration.

---

### Option C: Saga — Choreography
**How it works:** No central orchestrator. Each service publishes events; other services react. Complex failure handling — each service must know how to compensate.

**Pros:** No central orchestrator bottleneck. Loosely coupled.
**Cons:** Harder to reason about failure paths. Debugging is painful. Event storms possible.

**NeoBank interview recommendation:** AVOID for payments. Too complex. Choreography works for simpler, well-understood flows. Not recommended in interviews unless you can explain the failure paths completely.

---

### Option D: 2-Phase Commit (2PC)
**How it works:** Coordinator asks all participants to "prepare", then "commit". All must agree for commit to proceed.

**Pros:** Strong atomicity across distributed systems.
**Cons:** Blocking protocol — if coordinator crashes after prepare but before commit, participants block. Enormous complexity. Not practical across microservices.

**NeoBank interview recommendation:** WRONG answer for distributed microservices. 2PC works within a single database or tightly coupled systems (XA transactions). Mentioning it as a primary approach signals inexperience.

---

## Decision 5: Idempotency Key Design

### Option A: Client-generated UUID (Recommended)
**How it works:** Client generates a UUID and sends it in the `Idempotency-Key` header. Server stores it with a UNIQUE constraint.

**Pros:** Simple. Client controls uniqueness. UUID collision probability is negligible (2^122 space).
**Cons:** Client must persist and retry with the same key.

**Pattern:**
```
idempotency_key = UUID v4 (generated once per payment attempt)
Stored in: payments(idempotency_key) with UNIQUE constraint
Lookup: SELECT * FROM payments WHERE idempotency_key = $1
If found: return stored response
If not found: process and store
```

**NeoBank interview recommendation:** This is the standard fintech pattern. Always use it.

---

### Option B: Server-generated (after first request)
**How it works:** Client sends request without idempotency key. Server assigns one. Client must get it from the response before retrying.

**Pros:** Client doesn't need to manage keys.
**Cons:** First request is not idempotent. Race condition: if first response is lost, client doesn't have the key to retry safely.

**NeoBank interview recommendation:** Inferior to client-generated. Don't recommend this.

---

## Decision 6: Storage Pattern

### Option A: CRUD with Audit Log (Recommended)
**How it works:** `payments` table stores current state. `payment_events` table stores every state transition (append-only).

**Pros:** Simple. Queryable current state. Audit trail for compliance. Easy to implement.
**Cons:** Reconstructing historical state requires querying event log.

**NeoBank interview recommendation:** This is sufficient for 95% of cases. Use this.

---

### Option B: Event Sourcing
**How it works:** No current-state table. State is derived by replaying all events. Every mutation is an event.

**Pros:** Perfect audit trail. Can reconstruct state at any point in time. Natural event stream for downstream systems.
**Cons:** Complex queries require projections. Eventual consistency between write model and read projections. Event schema evolution is hard. Massive operational overhead.

**NeoBank interview recommendation:** OVERENGINEERING. The audit log table gives you 90% of the benefits without the complexity. Only recommend Event Sourcing if you're asked "how would you support time-travel queries on transaction state?" — even then, acknowledge the trade-off.

---

## Decision 7: Caching Strategy

### Option A: No cache on write path (Required)
**How it works:** Balance writes always hit the primary database. No cache invalidation complexity.

**Why:** Stale balance reads on the write path cause double-spend. Cache is dangerous here.

**NeoBank interview recommendation:** Never cache account balances on the write path.

---

### Option B: Redis cache on read path (Recommended for non-critical reads)
**How it works:** Transaction history and payment status can be cached in Redis with a short TTL (e.g., 30 seconds).

**Pros:** Reduces DB load for history queries.
**Cons:** Slightly stale data — acceptable for history display, not for balance checks.

**NeoBank interview recommendation:** Use Redis read cache for payment history. Never for balance writes.

---

### Option C: Memcached for payment status reads
**How it works:** After a payment is settled, store status in Memcached: `SET pay_01HXYZ SETTLED 300`. Clients polling for payment status hit Memcached first.

**Pros:** Simpler than Redis for this use case (no data structures needed, just key-value). Multi-get: fetch status of multiple payments in one round trip (useful for bulk status queries). Multi-threaded: handles high read concurrency better than single-threaded Redis.
**Cons:** No persistence. No pub/sub (can't push status updates). No data structures.

**NeoBank interview recommendation:** Valid for payment status polling cache. If Redis is already deployed, use it. Only add Memcached if you specifically need multi-threaded read performance at very high read concurrency.

---

### Option D: Write-through caching pattern
**How it works:** Every write to PostgreSQL simultaneously writes to the cache. The cache is always up-to-date — no TTL expiry needed. Cache miss only on cold start or eviction.

```
write_to_db(payment)
cache.set(payment.id, payment)  # synchronous, same transaction context
```

**Pros:** Cache always consistent with DB. No stale data. No cache miss after first population.
**Cons:** Every write adds cache latency. If cache write fails after DB write, they diverge — must handle carefully (write cache inside a finally block, or accept temporary inconsistency).

**When to choose:** For payment status: write-through ensures any status poll after a status change always gets fresh data from cache. Eliminates the TTL stale window problem.

**NeoBank interview recommendation:** Write-through is the right pattern for payment status cache. TTL becomes a safety net (eviction recovery) rather than the primary freshness mechanism.

---

### Option E: Write-behind (write-back) caching pattern
**How it works:** Writes go to cache first. Cache asynchronously writes to the database in batches. Reads from cache (always current). Database is eventually consistent.

**Pros:** Dramatically reduces write latency (write to memory, return immediately). Batching reduces DB I/O.
**Cons:** Data loss risk: if cache fails before flushing, recent writes are lost. Not acceptable for financial transactions.

**NeoBank interview recommendation:** NEVER for payment data. Data loss is unacceptable in fintech. Write-behind is for non-critical bulk writes (e.g., analytics counters, page view counts).

---

### Option F: L1/L2 cache hierarchy (Caffeine + Redis)
**How it works:** In-process Caffeine cache (L1, TTL=5s) per application node. Redis (L2, TTL=30s) shared across all nodes. Read path: L1 → L2 → DB. Write path: write to DB, invalidate L2, L1 expires naturally on TTL.

```java
// Caffeine L1 cache
Cache<String, Payment> l1 = Caffeine.newBuilder()
    .expireAfterWrite(5, SECONDS)
    .maximumSize(10_000)
    .build();

Payment get(String paymentId) {
    return l1.get(paymentId, id ->
        redis.get(id, () ->
            db.findById(id)));
}
```

**Pros:** L1 eliminates Redis round trips for hot payments (e.g., a payment being polled every second by a merchant dashboard). At 10K RPS with locality, 80%+ L1 hit ratio is achievable. Redis load reduced by 5-10x.
**Cons:** L1 staleness: up to 5 seconds. Acceptable for payment history display, not for authorization.

**NeoBank interview recommendation:** Mention for read-heavy endpoints (payment history, status polling). The L1/L2 hierarchy is a standard performance pattern for high-RPS services.

---

## Decision 8: Scaling Approach

### Option A: Vertical scaling + read replicas (Recommended to start)
**How it works:** Scale up the primary PostgreSQL instance. Add 2–3 read replicas for query offloading. Use PgBouncer for connection pooling.

**When sufficient:** Up to ~20K writes/s. NeoBank's current scale is within this range.

**NeoBank interview recommendation:** Start here. Mention that you'd shard by account_id if write volume grows beyond this.

---

### Option B: Horizontal sharding by account_id
**How it works:** Route writes to shard based on `account_id % N`. Each shard is an independent PostgreSQL instance.

**Challenge:** Cross-shard internal transfers (account A on shard 1, account B on shard 2) require Saga, not a single transaction.

**NeoBank interview recommendation:** Only bring up if the interviewer asks about 10x growth. Don't volunteer complexity.
