# User Wallet / Account Balance

## What This Is

The system that manages user account balances in NeoBank — the ledger that records every financial movement, enforces non-negative balance constraints, and serves as the source of truth for what money a user has and where it came from. Every payment, FX exchange, top-up, and withdrawal goes through this system.

## The Core Problems to Solve

### 1. Double-spend prevention
Two concurrent debits from the same account must not both succeed if the account has insufficient funds for both. Solution: pessimistic locking (SELECT FOR UPDATE) for concurrent debits, or optimistic locking with retry.

### 2. Balance accuracy under concurrent load
A user making 5 simultaneous card taps (race condition at a point-of-sale) must not leave the balance in an inconsistent state. Solution: database-level row locking ensures serial execution.

### 3. Efficient balance computation
Naively computing balance = SUM(all ledger entries) for every balance read is slow. A user with 5 years of transactions has 50,000+ ledger entries. Solution: balance snapshot + delta (sum only entries since last snapshot).

### 4. Historical balance queries
"What was my balance on January 1st?" — required for tax reporting, dispute resolution, and customer support. Solution: the ledger is immutable and append-only; querying all entries up to a timestamp gives the historical balance.

### 5. Multi-currency support
Users hold multiple currencies in NeoBank. Each currency is a separate "wallet." FX exchanges between wallets must be atomic. Solution: each account has one row per currency; FX exchanges debit one row and credit another in a single transaction.

## Key Numbers (memorize these)

| Metric | Value |
|--------|-------|
| NeoBank active users | 40M+ (global) |
| Peak concurrent balance updates | ~10,000/s |
| Average ledger entries per user (5 years) | ~50,000 |
| Balance read latency target | < 50ms |
| Balance write latency target | < 200ms |
| Snapshot frequency | Every 1,000 entries or daily |
| Currency pairs per user | Average 3-5 |
| Ledger retention | 7+ years (regulatory) |

## Sub-processes to Decompose

1. **Balance read** — current balance for display and pre-authorization checks
2. **Balance write** — credit/debit as part of a payment or transfer
3. **Reserve/release** — for card authorization (reserve funds, then confirm or release)
4. **Snapshot management** — periodic snapshots to avoid full ledger scans
5. **Historical balance** — balance at a point in time
6. **Multi-currency aggregation** — total balance across currencies in a reference currency
7. **Reconciliation** — detect and fix inconsistencies between ledger and snapshot

## The Simplest Architecture That Works

**Double-entry bookkeeping in PostgreSQL.** Every financial movement creates two ledger entries: a debit on one account and a credit on another. The ledger is append-only — immutable. The account balance is `snapshot + sum(entries since snapshot)`.

For concurrent debits: `SELECT FOR UPDATE` on the account row serializes concurrent access. Under high contention (same account receiving many payments simultaneously), consider a queue-based serialization approach.

**Don't use separate debit/credit services** — these concepts live in the same database transaction. Splitting them into services means distributed transactions.
