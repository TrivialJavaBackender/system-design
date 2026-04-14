# Payment Processing System

## What This Is

The core financial operation at NeoBank: moving money from one account to another, either internally (between NeoBank users) or externally (via card networks like Visa/Mastercard). Every other system in this repo depends on this one working correctly.

## The Core Problems to Solve

### 1. Exactly-once execution
A payment must execute exactly once, even if the client retries, the network drops mid-request, or a service crashes after writing to the DB but before responding. Solution: idempotency keys.

### 2. Consistency across accounts
Debiting account A and crediting account B must be atomic. If the credit fails after the debit succeeds, money disappears. Solution: database transaction for internal transfers; Saga with compensation for cross-service flows.

### 3. Authorization latency
Card authorization (the sync call that approves/declines a purchase at a merchant terminal) must complete in <300ms P99. The card network gives us ~2 seconds before timing out the authorization. Solution: keep the authorization path simple, synchronous, and co-located.

### 4. Settlement reconciliation
The money authorized at authorization time must reconcile with what actually clears and settles, sometimes days later at different amounts (e.g., hotel pre-auth vs actual charge). Solution: three-state transaction model (AUTHORIZED → CLEARED → SETTLED).

### 5. Partial failure recovery
If the payment service crashes after debiting but before crediting, or after authorizing but before recording, money is in an inconsistent state. Solution: idempotent operations, the outbox pattern for event publishing, and reconciliation jobs.

## Key Numbers (memorize these)

| Metric | Value |
|--------|-------|
| NeoBank DAU (approx.) | 10M+ |
| Peak payment RPS | ~5,000–10,000 |
| Card authorization P99 latency SLA | <300ms |
| Card network timeout | ~2 seconds |
| Settlement cycle | T+1 to T+3 |
| Idempotency window | 24 hours |
| Money precision | Minor units (pence, cents) — integer |

## Sub-processes to Decompose

1. **Authorization** — real-time approval/decline at point of sale (<300ms)
2. **Clearing** — card network sends transaction details for reconciliation (hours later)
3. **Settlement** — actual funds movement between issuing and acquiring banks (T+1 to T+3)
4. **Internal transfers** — between NeoBank accounts (synchronous, atomic DB transaction)
5. **Refunds** — reverse flow with its own authorization chain
6. **Dispute handling** — chargeback process (out of scope for initial design)

## The Simplest Architecture That Works

For **internal transfers** (NeoBank-to-NeoBank): a single `payments` service with a single PostgreSQL database, using a DB transaction to debit and credit atomically. No Saga needed.

For **card payments** (via Visa/MC): a `card-processing` service that calls the card network, then updates balances. Saga orchestration needed because the card network is external.

**Don't design both from scratch** — ask the interviewer which scope to focus on. Start with internal transfers (simpler), then extend to card payments.
