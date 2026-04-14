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

### Option C: CockroachDB
**How it works:** Distributed SQL with PostgreSQL wire compatibility. Serializable isolation across distributed nodes. Horizontal sharding built-in. Multi-region active-active.

**Pros:**
- Horizontal scaling with full ACID guarantees — addresses PostgreSQL's vertical scaling ceiling
- Multi-region: ledger entries written in the user's home region, replicated globally
- CHECK constraints, SELECT FOR UPDATE, and row-level locking — all work as in PostgreSQL
- PostgreSQL-compatible: minimal application code changes

**Cons:**
- Higher latency than single-node PostgreSQL: distributed consensus on every write adds 5-15ms
- More expensive than RDS PostgreSQL (CockroachDB Cloud pricing)
- Serializable isolation under high contention → more transaction retries (CockroachDB retries automatically but increases P99 latency)

**When to choose:** When NeoBank expands to multiple geographic regions and needs to minimize cross-region latency for balance updates (user in Singapore shouldn't hit a UK database). CockroachDB allows the ledger to be locally written in the user's region.

**NeoBank interview recommendation:** Right answer for multi-region expansion without application-level sharding. At single-region scale, PostgreSQL is simpler and cheaper.

---

### Option D: ScyllaDB for the ledger (append-only writes)
**How it works:** Use ScyllaDB exclusively for the append-only ledger_entries table. Balance is maintained in PostgreSQL. On each transaction, write the ledger entry to ScyllaDB (append-only, no updates) and update the balance in PostgreSQL.

**Pros:**
- ScyllaDB handles high write throughput for ledger entries without the InnoDB write amplification of PostgreSQL
- Sub-millisecond P99 write latency (no JVM GC pauses)
- Partition key = account_id → all of a user's entries on the same shard

**Cons:**
- Split architecture: two databases for one domain — complex consistency model
- Ledger entries in ScyllaDB + balance in PostgreSQL must be kept in sync
- If ScyllaDB write succeeds but PostgreSQL balance update fails → inconsistency
- No transactions across the two systems

**When to choose:** Only if PostgreSQL write throughput for ledger entries is demonstrably insufficient (>50K ledger writes/s). At 20K RPS (40K ledger entries — debit + credit), PostgreSQL handles it.

**NeoBank interview recommendation:** An interesting architecture for very high write volume. The split-database consistency problem makes this difficult to recommend unless PostgreSQL is genuinely the bottleneck.

---

### Option E: DynamoDB for ledger entries
**How it works:** Append-only ledger entries in DynamoDB. Each item: `{account_id (PK), entry_id (SK), amount, entry_type, created_at}`. Balance stored in a separate `accounts` DynamoDB item, updated with conditional writes.

**Pros:**
- Scales automatically without sharding configuration
- Conditional writes for balance updates: `ConditionExpression: "balance >= :amount"` — prevents negative balance without SELECT FOR UPDATE
- TTL for archiving old entries automatically

**Cons:**
- Conditional writes provide optimistic locking — under contention (many simultaneous debits on same account), retry rate increases
- No `CHECK (balance >= 0)` at the DB level — application must use ConditionExpression
- Complex historical balance queries — DynamoDB has no SUM aggregate; must read all entries and sum in application
- Cost at high volume: 40K writes/s × 2 capacity units/write = 80K WCUs/s ($288/hour at standard pricing)

**When to choose:** If you're all-in on DynamoDB/AWS and need auto-scaling for ledger writes. For a funded fintech, the cost and complexity of PostgreSQL + PgBouncer is lower.

**NeoBank interview recommendation:** Interesting point to raise about DynamoDB's conditional writes as an alternative to SELECT FOR UPDATE. But the lack of aggregate queries and high cost at this scale make PostgreSQL the right answer.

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

## Decision 8: Balance Read Caching

### Option A: No cache — read from DB directly (Recommended for write path)
**Why:** Cached balance on the write path risks double-spend. Always read balance from the primary DB under SELECT FOR UPDATE.

---

### Option B: Redis cache for display balance (read path only)
**How it works:** After each balance update, write the new balance to Redis: `SET balance:{account_id} {balance} EX 60`. The mobile app's balance display reads from Redis. The payment authorization path always reads from PostgreSQL.

**Pros:** Reduces PostgreSQL load for balance display (high read volume). Sub-millisecond response for the UI.
**Cons:** Display can be up to 60 seconds stale. Acceptable for display, not for authorization.

**NeoBank interview recommendation:** Separate display reads (Redis, stale OK) from authorization reads (PostgreSQL, always fresh). Make this distinction explicit in your design.

---

### Option C: Memcached for balance display
**How it works:** Same pattern as Redis for the display balance. Memcached's multi-get allows fetching multiple account balances in a single round trip (useful for displaying balances across multi-currency accounts).

**Pros:**
- Multi-get: fetch GBP, EUR, USD balances in one command → single round trip for a multi-currency dashboard
- Simpler than Redis for this use case (just get/set, no data structures needed)

**Cons:**
- No persistence — balance cache is lost on restart (fine since DB is authoritative)
- No replication — a Memcached node failure means cache miss → DB fallback

**NeoBank interview recommendation:** Memcached's multi-get is a genuine advantage for multi-currency balance display. If Redis is already in the stack, use Redis pipeline for the same effect.

---

### Option D: Hazelcast Near Cache for balance reads
**How it works:** Hazelcast distributed map stores account balances. Each Notification Service JVM maintains a Near Cache (L1 local copy) of recently accessed balances. Invalidation messages propagate when the canonical balance changes.

**Pros:**
- Near Cache eliminates network round trips for hot accounts (e.g., merchant account receiving many payments)
- Invalidation-based: when balance changes, all Near Cache copies are invalidated immediately
- Distributed: no single Redis node as a hotspot for a high-throughput merchant account

**Cons:**
- Hazelcast Near Cache invalidation adds complexity — distributed invalidation can have lag under partition
- Balance authorization must bypass Near Cache and read from PostgreSQL (SELECT FOR UPDATE)
- Operational overhead of Hazelcast cluster

**When to choose:** When a small number of "hot" accounts (high-volume merchants, internal settlement accounts) are read millions of times per second for display purposes, and Redis becomes a bottleneck for those specific keys.

**NeoBank interview recommendation:** Niche — Redis handles the hot account read pattern well with read replicas. Mention Hazelcast Near Cache as a theoretical optimization for extreme hot-key scenarios.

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
