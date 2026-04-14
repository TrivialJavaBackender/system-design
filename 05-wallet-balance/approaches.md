# Wallet / Balance — Approaches

## Decision 1: Ledger Design

### Option A: Double-Entry Bookkeeping (Recommended)
**How it works:** Every financial movement creates exactly two ledger entries: a DEBIT on one account and a CREDIT on another. The sum of all debits equals the sum of all credits — always. This is how banks have done accounting for 500+ years.

**Pros:**
- Self-auditing: if total debits ≠ total credits, money was created or destroyed — immediate inconsistency detection
- Complete audit trail for every penny
- Natural representation of financial transactions
- Regulatory compliance (banks are required to use this model)

**Cons:**
- Two rows per transaction vs one
- Slightly more complex queries

**Example:**
```
Transfer £10 from Alice to Bob:
  DEBIT  Alice's account  £10  (running_balance: £90)
  CREDIT Bob's account    £10  (running_balance: £35)
```

**NeoBank interview recommendation:** This is the ONLY correct answer for a fintech ledger. If you propose a single-entry ledger (just track debits on the source account), expect immediate correction from the interviewer.

---

### Option B: Single-Entry Ledger
**How it works:** One row per transaction on the affected account. Track credits (+) and debits (-) on each account independently.

**Pros:** Simpler schema. One row per operation.
**Cons:** No built-in consistency check. Easy for money to disappear between a debit and a credit. Not the accepted accounting standard. Fails audit requirements.

**NeoBank interview recommendation:** WRONG. Never propose this for a financial system.

---

## Decision 2: Balance Calculation Strategy

### Option A: Snapshot + Delta (Recommended)
**How it works:** Periodically (daily or every N entries), compute and store the current balance as a snapshot. For current balance: `snapshot.balance + SUM(entries since snapshot)`.

**Pros:**
- Query only recent entries (since last snapshot) — O(days since snapshot), not O(account lifetime)
- Historical queries still possible by summing from beginning (or from nearest preceding snapshot)
- Simple to implement

**Performance:** If snapshots run daily, and a user makes 50 transactions/day, balance = snapshot + SUM(50 rows) — very fast.

**Cons:**
- Snapshot must be kept in sync with ledger (reconciliation needed)
- Snapshot job adds complexity

**NeoBank interview recommendation:** This is the right approach. Balance = snapshot + delta is the industry standard.

---

### Option B: Current balance column (materialized balance)
**How it works:** The `accounts` table has a `balance` column that is updated atomically with every debit/credit (as shown in the architecture). No SUM needed for current balance.

**Pros:** Instant current balance read (single row SELECT).
**Cons:** Must always update both the balance column AND insert ledger entries in the same transaction. The balance column is derived from the ledger — if they diverge (bug), reconciliation is needed.

**Important:** This is actually what the architecture uses — the `balance` column in `accounts` is the materialized/denormalized balance. The ledger is the source of truth; the balance column is a performance optimization.

**NeoBank interview recommendation:** Use the materialized balance column for current reads (fast). Keep the ledger as the source of truth. Snapshot + delta for historical queries.

---

### Option C: SUM(all ledger entries) on every read
**How it works:** No balance column. Every balance read does `SELECT SUM(amount) WHERE account_id = X`.

**Pros:** Ledger is the single source of truth. No synchronization needed.
**Cons:** For a user with 50,000 entries (5 years of daily transactions), this is a table scan of 50,000 rows on every balance check. At 10K RPS, this is catastrophic.

**NeoBank interview recommendation:** WRONG at scale. Fine for prototyping. In production, always use a materialized balance column or snapshot+delta.

---

## Decision 3: Concurrency Control for Debits

### Option A: Pessimistic Locking — SELECT FOR UPDATE (Recommended)
**How it works:** `SELECT ... FOR UPDATE` acquires a row lock on the account row. Any concurrent transaction trying to lock the same row blocks until the first transaction commits.

```sql
BEGIN;
SELECT id, balance FROM accounts WHERE id = $account_id FOR UPDATE;
-- [check balance >= amount]
UPDATE accounts SET balance = balance - $amount WHERE id = $account_id;
-- [insert ledger entry]
COMMIT;
```

**Pros:** Safe. Simple. Zero risk of double-spend — concurrent transactions are serialized.
**Cons:** Reduces throughput on hot accounts (e.g., a merchant receiving many simultaneous payments). Under high contention, transactions queue up, increasing latency.

**When to choose:** Debit operations (where non-negative check is critical). The cost of a retry is higher than the lock latency.

**NeoBank interview recommendation:** Use pessimistic locking for debits. Mention that under extreme contention, you'd add queue-based serialization.

---

### Option B: Optimistic Locking — Version Column + Retry
**How it works:** Add a `version` column to accounts. Read balance + version. In UPDATE, check `WHERE version = $read_version`. If 0 rows updated, another transaction won. Retry.

```sql
-- Read
SELECT balance, version FROM accounts WHERE id = $account_id;
-- [check balance >= amount]
-- Update
UPDATE accounts
SET balance = balance - $amount, version = version + 1
WHERE id = $account_id AND version = $read_version;
-- If 0 rows affected: retry
```

**Pros:** No blocking. Higher throughput under low contention.
**Cons:** Under high contention (many concurrent debits on same account), retry rate spikes. Retry storms can cause cascading latency. Risk of livelock.

**When to choose:** Read-heavy operations or low-contention writes. NOT for concurrent debits on popular accounts.

**NeoBank interview recommendation:** Mention as an alternative, explain why pessimistic is better for debits. "The retry cost under contention is higher than the lock wait time."

---

### Option C: Database CHECK constraint as last resort
**How it works:** `CHECK (balance >= 0)` in the table definition. If a bug bypasses the application-level check, the DB rejects the update.

**Why:** Defense in depth. If any code path misses the balance check, the DB constraint catches it.

**NeoBank interview recommendation:** ALWAYS add this. It's a database constraint, not a concurrency strategy. Use it in addition to pessimistic locking.

---

## Decision 4: Deadlock Prevention

### The Problem
If two transactions try to transfer between Account A and Account B simultaneously:
- Tx1: locks A, tries to lock B
- Tx2: locks B, tries to lock A
→ Deadlock

### Solution: Consistent lock ordering (Recommended)
Always lock accounts in the same order (e.g., alphabetical by account ID):

```sql
SELECT * FROM accounts
WHERE id IN ($from_id, $to_id)
ORDER BY id  -- smallest UUID first
FOR UPDATE;
```

**Why this works:** If both Tx1 and Tx2 try to lock {A, B} in alphabetical order, one will get A first and proceed to get B. The other will wait on A until Tx1 completes. No deadlock.

**NeoBank interview recommendation:** Always mention lock ordering. This is a classic interview question for this topic.

---

## Decision 5: Database Choice

### Option A: PostgreSQL (Recommended)
**How it works:** ACID transactions, row-level locking, CHECK constraints, strong consistency.

**Pros:** Everything you need for a financial ledger. Mature, battle-tested. CHECK constraint for balance >= 0. Row-level locking for concurrent debits. ACID for atomic debit+credit.
**Cons:** Vertical scaling ceiling. Read replicas for scaling reads.

**NeoBank interview recommendation:** This is the answer. Always.

---

### Option B: Cassandra
**How it works:** Distributed wide-column store. Scalable writes.

**Why not:** No multi-row atomic transactions. `balance >= 0` CHECK not possible. Eventual consistency risks double-spend. You'd need application-level locking, effectively reimplementing what PostgreSQL gives you for free. The result is more complex AND less safe.

**NeoBank interview recommendation:** WRONG for a ledger. Cassandra for historical storage only (append-only writes of ledger entries, never for balance updates).

---

## Decision 6: Historical Balance Query Strategy

### Option A: Ledger scan with checkpoint (Recommended)
**How it works:** Find the most recent snapshot before the target date. Sum entries from snapshot to target date.

```sql
-- Balance on 2024-01-01:
SELECT snapshot.balance + COALESCE(SUM(delta.net), 0)
FROM balance_snapshots AS snapshot
LEFT JOIN (
    SELECT SUM(CASE WHEN entry_type IN ('CREDIT') THEN amount ELSE -amount END) AS net
    FROM ledger_entries
    WHERE account_id = $id
    AND created_at BETWEEN snapshot.snapshot_at AND '2024-01-01'
) delta ON true
WHERE snapshot.account_id = $id
AND snapshot.snapshot_at <= '2024-01-01'
ORDER BY snapshot.snapshot_at DESC
LIMIT 1;
```

**NeoBank interview recommendation:** This is the right approach.

---

### Option B: Full ledger scan
**How it works:** SUM all entries from beginning of time to target date.

**Pros:** Correct without snapshots.
**Cons:** O(account lifetime) — too slow for accounts with years of history.

**NeoBank interview recommendation:** Only for accounts with short history. Not scalable.

---

## Decision 7: Reserve / Release Pattern

### The Problem (Card Authorization)
A card authorization reserves funds at authorization time. The actual charge may be lower (hotel pre-auth vs final bill). The reservation must be released if the card declines at clearing.

### Solution: Two-field balance model (Recommended)
```sql
-- accounts table:
balance  BIGINT  -- available balance (funds the user can spend)
reserved BIGINT  -- funds locked by pending authorizations
-- spendable = balance - reserved
```

**Reserve:** `reserved += amount` when authorization approved
**Confirm:** Convert reservation to actual debit: `balance -= final_amount; reserved -= original_amount`
**Release:** `reserved -= amount` when authorization expires or is declined

**NeoBank interview recommendation:** Always explain this two-field model. It's the correct representation of card authorization mechanics.
