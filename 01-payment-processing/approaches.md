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
