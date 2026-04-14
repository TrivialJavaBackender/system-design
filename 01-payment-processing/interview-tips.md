# Payment Processing — Interview Tips

## 5 Clarifying Questions to Ask (YOU lead this)

Ask these in the first 5 minutes. Don't wait to be prompted.

**1. "What are the primary payment flows in scope — internal NeoBank-to-NeoBank transfers, card payments via Visa/Mastercard, or both?"**
Why: The architecture is very different. Internal = DB transaction. Card = Saga + card network integration. Starting with internal is simpler and lets you add card complexity incrementally.

**2. "What's the expected scale — DAU, peak payment RPS, and is there a specific latency SLA for card authorization?"**
Why: Drives DB choice (PostgreSQL vs sharded), synchronous vs async patterns, and whether you need Redis caching.

**3. "Is settlement in scope, or just authorization? And do we handle external bank transfers (SWIFT/SEPA)?"**
Why: Authorization is real-time. Settlement is batch (T+1 to T+3). External transfers add correspondent banking complexity. Scoping this saves 20 minutes.

**4. "Do we support multiple currencies? And is FX conversion part of this system or delegated to a separate FX service?"**
Why: Multi-currency adds currency conversion logic, FX rate dependency, and reporting complexity. If a separate FX service exists, just integrate with it.

**5. "What's the refund and dispute flow — is that in scope, or should I design the core payment flow first and flag refunds as an extension?"**
Why: Refunds are the reverse of payments, but with different authorization rules. Disputes involve chargebacks, time windows, and card network involvement. Agreeing to leave this out saves time.

---

## User Stories to Map Before Designing

Think through these journeys before drawing any diagrams.

**Story 1: Happy path internal transfer**
> Alice (NeoBank user) sends £25 to Bob (NeoBank user) from the app. Both are notified instantly. Alice's balance decreases, Bob's increases.

**Story 2: Card payment at merchant**
> Carol taps her NeoBank card at a coffee shop. The terminal shows "APPROVED" in 2 seconds. Carol gets a push notification. Her balance shows a pending transaction.

**Story 3: Insufficient funds**
> Dave tries to pay £150 but has £80. The payment is declined at the card terminal. Dave gets a push notification explaining why.

**Story 4: Network failure — client retry**
> Eve sends a payment. The network drops before she gets a response. The payment actually went through on the server. Eve retries — the idempotency key ensures she gets the same result, not a double-charge.

**Story 5: Merchant pre-authorization and adjustment**
> A hotel pre-authorizes £500 at check-in. At check-out, they charge £430. The payment goes through AUTHORIZED → CLEARED (at £430) → SETTLED.

From these stories, identify: where does idempotency matter? Where are the failure points? What does the user see in each case?

---

## The 3 Most Likely Interviewer Questions

**Q1: "How do you prevent double-charging if the client retries?"**
Strong answer: "The client generates a UUID as an Idempotency-Key and sends it with every request. The server stores it with a UNIQUE constraint in the payments table. On receipt, I look up the idempotency key first. If found and COMPLETED, I return the stored response without processing again. If found and FAILED, I allow a retry. The window is 24 hours — after that, a new request with the same key is treated as new. This makes all payment writes safe to retry."

**Q2: "What happens if the payment service crashes after debiting Account A but before crediting Account B?"**
Strong answer: "For internal transfers, debit and credit happen in a single DB transaction — if the process crashes, the transaction rolls back automatically. No money is lost or duplicated. For card payments where the card network call is between steps, I use a Saga: the card network reservation step has a compensation action. If we crash after network approval but before our DB write, the reconciliation job detects the mismatch between card network state and our DB and corrects it. I'd also add a timeout on the reservation to auto-expire if not confirmed."

**Q3: "How do you handle a sudden 10x spike in payment volume?"**
Strong answer: "The Payment Service is stateless, so I scale horizontally behind a load balancer — 10x traffic → 10x instances, ready in seconds with auto-scaling. The DB is the bottleneck. First line of defense: connection pooling via PgBouncer. Second: read replicas take payment history traffic off the primary. Third: if writes exceed primary capacity, I'd shard by account_id — but I'd flag this as a 10x growth solution, not a day-one requirement. For queue consumers (notification, fraud), SQS auto-scales consumer invocations."

---

## Weak Answer vs Strong Answer

### Topic: Handling partial failures in card authorization

**Weak answer:**
> "I would use Kafka to publish events and make the system eventually consistent."

Why it's weak: Doesn't address the actual problem (money was reserved but not confirmed). "Eventually consistent" is dangerous for money. Kafka doesn't solve the atomicity problem between the card network call and the DB write. No compensation logic described.

**Strong answer:**
> "The risk is: we call the card network and it approves, but then our DB write fails. The merchant gets approval but we have no record. Here's how I handle it:
> 1. Before calling the card network, I write a PENDING payment record to the DB.
> 2. I call the card network. If it approves, I update to AUTHORIZED. If this update fails, a reconciliation job runs every 5 minutes and detects payments in PENDING state for more than 2 minutes — it queries the card network API for the current authorization status and updates accordingly.
> 3. Idempotency on the card network call: I include a unique reference that lets me query 'was this authorization already submitted?' if I need to retry.
> This gives me a complete audit trail and recovery path for every failure mode."

---

### Topic: Database choice for payments

**Weak answer:**
> "I'd use Cassandra for scalability."

Why it's weak: Cassandra has no multi-row transactions. Atomic debit+credit is impossible without application-level locking. The candidate showed pattern-matching ("Cassandra = scale") without reasoning about the requirements.

**Strong answer:**
> "I'd use PostgreSQL. Here's why: payment processing requires atomic debit+credit — both must succeed or both must fail. PostgreSQL gives me that with ACID transactions in a single DB call. Cassandra would require me to implement two-phase locking at the application level, which is complex and fragile. At 10K RPS, PostgreSQL with connection pooling via PgBouncer and 2-3 read replicas handles this comfortably. I'd only consider sharding if write volume grew to 50K+ RPS sustained."

---

## Key Numbers to Memorize

| Metric | Value | Context |
|--------|-------|---------|
| Card network authorization timeout | 2 seconds | Visa/MC give NeoBank 2s to respond |
| Target P99 authorization latency | < 300ms | Internal SLA — leaves buffer for card network |
| Peak internal payment RPS | ~5,000–10,000 | At 10M DAU with payment activity |
| PostgreSQL max connections (typical) | ~500 | Why PgBouncer is needed |
| PgBouncer multiplexing ratio | 100:1 typical | 500 app clients → 5 DB connections |
| Idempotency key window | 24 hours | After this, key is expired |
| Settlement cycle | T+1 to T+3 | Card network timing |
| Reconciliation job frequency | Every 5–15 min | Detect and fix inconsistencies |
| SQS message retention (default) | 4 days | Default retention for retries |
| Redis TTL for limits cache | 60 seconds | Balance recency vs DB load |

---

## Fintech-Specific Gotchas

**1. Money must be in minor units (integers)**
Never store £10.50 as `10.50` (FLOAT). Store as `1050` (pence). FLOAT has rounding errors that accumulate in financial calculations. Use `BIGINT` in the DB. When displaying, divide by 100 at the API boundary.

**2. Idempotency is not optional**
Every payment write endpoint must support idempotency. Without it, client retries after network failure cause double-charges. This is a fundamental reliability requirement, not an optimization.

**3. The outbox pattern solves a subtle bug**
If you publish an SQS event synchronously inside a DB transaction, and the transaction commits but the SQS publish fails, the event is lost. The outbox pattern writes the event to the DB inside the same transaction, and publishes asynchronously. This guarantees at-least-once event delivery.

**4. Card PANs must never be stored in application databases**
This is PCI-DSS Level 1 compliance. Raw card numbers must be tokenized immediately upon receipt. Your application stores tokens only. Violation = massive fines and loss of card network membership.

**5. PSD2 Strong Customer Authentication (SCA)**
Transactions above €30 in the EU require SCA (two-factor authentication). Your authorization flow must check if SCA is required and, if so, challenge the user before approving.

**6. Reconciliation is mandatory, not optional**
No matter how good your system is, network failures, clock skew, and vendor bugs will cause inconsistencies. A daily reconciliation job comparing your records with card network clearing files catches and corrects these. This is a regulatory requirement, not an engineering nicety.

**7. Idempotency on compensation (Saga)**
If the Saga compensation step (reverse debit) is retried, it must be idempotent. Otherwise, a double-reversal returns more money than was taken. Store compensation status alongside the payment record.

---

## Common Overengineering Traps for This Topic

| Trap | Why it's tempting | Why to avoid it |
|------|------------------|-----------------|
| Event Sourcing for payments | "Perfect audit trail!" | Audit log table gives 90% of the benefit. Projections and schema evolution in ES are complex. |
| Kafka for payment events | "High throughput, replay!" | SQS handles the fan-out. Kafka adds infrastructure and operational complexity for no benefit here. |
| CQRS for payment reads/writes | "Separate read models!" | Read replicas give you the same read scaling. CQRS adds two codepaths and synchronization lag. |
| Choreography-based Saga | "Loose coupling!" | Distributed failure logic is a debugging nightmare. Orchestration is simpler and debuggable. |
| Cassandra for transaction storage | "Massive scale!" | Cassandra can't do multi-row transactions. PostgreSQL handles the load with replicas. |
| Microservices for every function | "Separation of concerns!" | Authorization, clearing, settlement in one service is fine. Splitting adds coordination overhead. |
| 2PC for distributed transactions | "True atomicity!" | 2PC is blocking and has coordinator crash failure modes. Saga with compensation is more resilient. |

---

## How to Structure Your Verbal Explanation

**Minute 0–2:** Decompose the problem
> "A payment system has three main sub-problems: initiating and authorizing a payment, moving funds atomically, and handling failures and retries. Let me ask a few questions to confirm scope..."

**Minute 2–12:** Requirements phase
> "Based on your answers: here are my functional requirements... here are my non-functional requirements: 10K RPS, <300ms P99 authorization, strong consistency for balances. I'll start with internal transfers and extend to card payments."

**Minute 12–28:** High-level design
> "Let me draw the main components. I have: API Gateway, Payment Service as orchestrator, Wallet Service for balance management, Limits Service for velocity checks, Fraud Service for scoring, and Notification Service for events. Payment Service calls Wallet and Limits synchronously because we need answers before proceeding. Notifications go through SQS asynchronously because payment success shouldn't wait for notification delivery. I'm using PostgreSQL — here's why..."

**Minute 28–38:** Low-level design
> "Let me show the key tables and APIs. The payments table has a UNIQUE constraint on idempotency_key — this is how we handle retries safely. Money is stored in pence as BIGINT — never floats. The key endpoint is POST /v1/payments which requires an Idempotency-Key header..."

**Minute 38–48:** Resilience
> "Let me walk through the failure modes. If the process crashes mid-transaction: PostgreSQL rolls back. If the card network is slow: circuit breaker opens, we return 503. If SQS messages pile up: consumers auto-scale. I'd add a reconciliation job every 5 minutes to detect payments stuck in PENDING state..."

**Minute 48–55:** Wrap-up
> "That covers the end-to-end design. To summarize the key decisions: PostgreSQL for ACID guarantees, DB transactions for internal transfers, Saga orchestration for card payments, client-side idempotency keys, outbox pattern for reliable event publishing. Is there any area you'd like to go deeper on?"
