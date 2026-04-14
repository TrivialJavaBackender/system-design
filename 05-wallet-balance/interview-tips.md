# Wallet / Balance — Interview Tips

## 5 Clarifying Questions to Ask (YOU lead this)

**1. "Does this cover multiple currencies per user (multi-wallet), or a single currency per account?"**
Why: Multi-currency adds significant complexity — separate balance per currency, FX exchanges between wallets, total balance aggregation requires live FX rates. Clarifying this scopes the problem correctly.

**2. "Do we need to support overdraft, or is the balance strictly non-negative?"**
Why: If overdraft is supported, the `CHECK (balance >= 0)` constraint must be removed or conditional. If not (NeoBank's standard model), the constraint is a strong safety guarantee. Clarifying removes ambiguity.

**3. "Is there a card authorization reserve/release flow (pre-authorization), or are all payments immediate debits?"**
Why: Reserve/release adds the `reserved` column, the reservation expiry job, and the confirm/partial-confirm flow. If card payments are not in scope, this can be simplified.

**4. "What's the expected volume of ledger entries per user — are there high-velocity accounts like businesses with thousands of transactions per day?"**
Why: High-velocity accounts stress the snapshot+delta approach. A business with 10,000 transactions/day between snapshots means delta scans of 10,000 rows. This drives snapshot frequency decisions.

**5. "Do we need historical balance queries (balance at a specific past date), or only current balance?"**
Why: Historical queries require the full ledger to be queryable and drive the snapshot design. If only current balance is needed, the design is simpler (just the materialized balance column).

---

## User Stories to Map Before Designing

**Story 1: Check balance**
> Alice opens the NeoBank app. The home screen shows £475.50 in her GBP wallet, €120.00 in her EUR wallet. The balance is current (updated within the last 5 minutes).

**Story 2: Send money — happy path**
> Bob sends £25 to Carol. Bob's GBP balance immediately drops by £25. Carol's GBP balance immediately increases by £25. Both receive a push notification. If Bob didn't have £25, the payment is declined instantly.

**Story 3: Concurrent payments — race condition**
> Dave has £100. He taps "pay" on two terminals simultaneously. The system must ensure he can't spend £100 twice. Only one payment succeeds; the other is declined with "insufficient funds."

**Story 4: Card authorization and settlement**
> Eve uses her card at a hotel — pre-authorized for £500 (check-in). Her app shows available balance = £0 (all reserved). At check-out, the hotel charges £420. Eve gets £80 back immediately. Her ledger shows: RESERVE £500, CONFIRM £420, RELEASE £80.

**Story 5: Historical balance inquiry**
> Frank's accountant needs his balance on December 31st for tax purposes. The system returns the exact balance at 23:59:59 on that date, derived from the immutable ledger.

---

## The 3 Most Likely Interviewer Questions

**Q1: "How do you prevent a user from spending the same money twice (double-spend)?"**
Strong answer: "Double-spend is prevented through database-level pessimistic locking. Before debiting an account, I execute SELECT balance, reserved FROM accounts WHERE id = $account_id FOR UPDATE. This acquires a row-level lock that blocks any other transaction trying to modify the same account row. I then check that balance - reserved >= debit_amount. If two concurrent payments try to debit from the same account, one gets the lock and proceeds; the other waits. When the first commits and releases the lock, the second reads the new, lower balance. If it's now insufficient, it returns 422. The CHECK (balance >= 0) constraint at the database level is a second line of defense — even if my application code has a bug, the DB rejects any update that would make balance negative."

**Q2: "How do you design the balance calculation to be efficient at scale — a user might have 50,000 ledger entries?"**
Strong answer: "I use two strategies. First, a materialized balance column in the accounts table. The current balance is always pre-computed — no SUM needed for displaying or authorizing against the current balance. On every debit/credit, I atomically update this column in the same transaction as the ledger entry INSERT. For historical queries (what was my balance on January 1st?), I use a snapshot + delta approach: periodically (daily or every 1,000 entries), I store a snapshot of the balance at a specific ledger entry ID. To get balance at date T, I find the nearest snapshot before T and sum only the ledger entries from that snapshot to T. For a daily snapshot, I'm summing at most one day's worth of entries, not the full ledger history."

**Q3: "How do you handle a hotel pre-authorization that's different from the final charge?"**
Strong answer: "This requires a reservation model. The accounts table has two fields: balance (available) and reserved (locked). When the hotel pre-authorizes £500, I don't debit the balance yet — I add £500 to reserved. The user's spendable amount is balance - reserved. At check-out, the hotel sends a clearing for £420. I then confirm the reservation: debit balance by £420 (the actual charge), and reduce reserved by £500 (the original reservation), effectively releasing the £80 difference. This produces three ledger entries: RESERVE £500, CONFIRM £420, RELEASE £80. If the hotel never sends a clearing (unusual case), a background job expires reservations after a configurable window (e.g., 7 days) by converting them to RELEASE entries."

---

## Weak Answer vs Strong Answer

### Topic: Preventing double-spend

**Weak answer:**
> "I'd check the balance before debiting and return an error if it's too low."

Why it's weak: Doesn't handle concurrent debits. If two requests read the balance simultaneously (both see £100), both pass the check, both debit £100 — resulting in a -£100 balance. Shows lack of understanding of race conditions and database concurrency.

**Strong answer:**
> "A simple 'check then debit' in application code is vulnerable to race conditions. Two concurrent requests can both read £100, both pass the check, and both execute the debit — resulting in -£100. The solution is to move the concurrency control into the database. I use SELECT FOR UPDATE to acquire a row lock before the balance check. With the lock held, no other transaction can read or modify this account row until I commit. The balance check and update happen atomically within the lock scope. Additionally, I add a CHECK (balance >= 0) constraint at the database level — this catches any application-level bugs that bypass the lock. The constraint is my last line of defense."

---

### Topic: Ledger design

**Weak answer:**
> "I'd have a transactions table that records each payment as a row with a positive or negative amount."

Why it's weak: Single-entry bookkeeping doesn't have a self-consistency check. Money can disappear between a debit row and a credit row with no way to detect it. Not the accounting standard. Fails audit requirements.

**Strong answer:**
> "I'd use double-entry bookkeeping — the accounting standard used by banks for 500 years. Every financial movement generates exactly two ledger entries: a DEBIT on the source account and a CREDIT on the destination account. They're linked by a transaction_id. The invariant is: SUM(all DEBIT entries) = SUM(all CREDIT entries) — always. If this ever isn't true, money was created or destroyed, and my nightly reconciliation detects it immediately. The ledger is append-only — no UPDATE or DELETE — so it's a complete, tamper-evident audit trail. This is required for PCI-DSS and banking regulation compliance."

---

## Key Numbers to Memorize

| Metric | Value | Context |
|--------|-------|---------|
| Average ledger entries (5-year user) | ~50,000 | Why you can't SUM the full ledger on every read |
| Peak concurrent balance updates | ~10,000/s | Drives DB scaling approach |
| Balance read P99 | < 50ms | Requires materialized balance column |
| Balance write P99 | < 200ms | Includes lock acquisition + ledger write |
| Snapshot frequency | Daily or every 1,000 entries | Delta scan window |
| Lock wait timeout | 2 seconds | After which, return 408 timeout |
| Reservation expiry | 7 days (card), 24h (bank transfer) | Business rule |
| Ledger retention | 7 years | Regulatory requirement |
| Reconciliation frequency | Nightly | Detect balance column vs ledger divergence |

---

## Fintech-Specific Gotchas

**1. Never use cache for debit authorization balance checks**
The authorization check ("is balance >= debit amount?") must read from the primary DB. A 5-second stale Redis cache can allow double-spend. Cache is only for display.

**2. Lock ordering prevents deadlock**
If Service A locks account 1 then account 2, and Service B locks account 2 then account 1, deadlock occurs. Always sort the list of accounts to lock and lock them in consistent order (alphabetical by UUID). Without this, you'll see deadlocks in production under concurrent bi-directional transfers.

**3. The ledger is the source of truth — the balance column is a derived materialization**
If they diverge (due to a bug, partial failure, or hardware issue), the ledger wins. Reconciliation detects divergence. Never "trust" the balance column without periodic verification against the ledger.

**4. Balance in minor units**
Store £10.50 as 1050 (pence), not 10.50 (float). Japanese Yen has no minor unit (1 yen = 1 unit). Kuwaiti Dinar has 3 decimal places (1 KWD = 1000 fils). Know ISO 4217.

**5. GDPR and ledger immutability conflict**
GDPR's right to erasure cannot be applied to financial ledger entries (regulatory requirement to retain them). Resolution: pseudonymize the user_id reference after account closure — replace with a non-identifiable UUID. The financial records remain; the link to the person is severed.

**6. Concurrency at the Wallet Service level, not the caller level**
Payment Service should not implement its own concurrency control. Concurrency is the Wallet Service's responsibility. Payment Service calls Wallet Service and handles 422 INSUFFICIENT_FUNDS — it doesn't need to know about locks.

---

## Common Overengineering Traps

| Trap | Why it's tempting | Why to avoid it |
|------|------------------|-----------------|
| Cassandra for the ledger | "Append-only writes! Scale!" | Can't do multi-row atomic transactions. PostgreSQL is correct here. |
| Event Sourcing as primary pattern | "The ledger is event sourcing!" | Double-entry bookkeeping IS the event store. Adding a full ES framework on top is redundant. |
| Separate services for debit and credit | "Separation of concerns!" | Debit and credit are one atomic operation. Splitting them requires a distributed transaction. |
| CQRS with separate read/write models | "Read scaling!" | PostgreSQL read replicas give the same benefit without maintaining two codepaths. |
| Optimistic locking for debits | "Higher throughput!" | Retry storms under contention. The cost of retrying an insufficient-funds check is worse than the lock wait. |
| Real-time total balance in a single field | "Convenient for display!" | Total balance in a reference currency depends on live FX rates — can't be pre-stored. Compute at display time. |

---

## How to Structure Your Verbal Explanation

**Minute 0–2:** Decompose the problem
> "A wallet/balance system has three core challenges: consistency under concurrent debits (double-spend prevention), efficient balance calculation (you can't sum 50,000 ledger entries on every request), and an immutable audit trail. Let me confirm scope..."

**Minute 2–12:** Requirements
> "Non-negative balance strictly enforced. Multi-currency. Historical balance queries needed. Regulatory retention 7 years. Peak 10K balance updates/s."

**Minute 12–28:** High-level design
> "The core data model is double-entry bookkeeping — every financial event creates two ledger entries. The accounts table has a materialized balance column for fast reads. The ledger is append-only. For concurrency: SELECT FOR UPDATE on the account row serializes debits. Lock in alphabetical account ID order to prevent deadlock. I use a snapshot + delta pattern for balance calculation..."

**Minute 28–38:** Low-level design
> "Key tables: accounts (balance, reserved columns), ledger_entries (append-only, partitioned by year), balance_snapshots. Reserve/release: the reserved column tracks pending card authorizations. Confirm-reserve adjusts balance and reserved in one transaction. All amounts in minor units. CHECK (balance >= 0) as DB-level constraint..."

**Minute 38–48:** Resilience
> "Nightly reconciliation: sum the ledger for every account and compare to accounts.balance — discrepancy is a P0 alert. Snapshot job runs daily to keep delta scan windows small. Reservation expiry job runs every 5 minutes to release stale card reservations. Redis cache for display-only balance reads — never used for authorization..."
