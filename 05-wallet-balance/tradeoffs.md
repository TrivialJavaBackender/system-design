# Wallet / Balance — Tradeoffs

## Decision Tables

### Ledger Design

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Ledger type | Double-entry (DEBIT + CREDIT per transaction) | Single-entry (one row per account affected) | Single-entry | Double-entry | Double-entry is self-auditing: total debits = total credits always. Single-entry allows money to appear/disappear silently. Regulatory standard. |
| Ledger mutability | Append-only (no UPDATE/DELETE) | Mutable (allow corrections) | Append-only | Append-only | Mutable ledgers can be tampered with, intentionally or accidentally. Corrections are made via reversal entries, not edits. |
| Transaction grouping | transaction_id links debit+credit pair | No grouping | transaction_id | transaction_id | Without grouping, it's impossible to identify which debit corresponds to which credit. Critical for dispute resolution. |

---

### Balance Calculation

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Current balance | Materialized column (accounts.balance) | SUM(ledger_entries) on every read | Materialized column | Materialized column | SUM of 50,000 ledger entries on every balance check at 10K RPS = catastrophic. Materialized column is a single row read. |
| Historical balance | Snapshot + delta | Full ledger SUM | Full SUM (for short history) | Snapshot + delta | Full SUM for a 5-year-old account scans 50,000+ rows. Snapshot + delta scans only recent entries. |
| Snapshot frequency | Daily | Every 1000 entries | Daily | Daily OR every 1000 entries (whichever comes first) | Daily snapshots limit the delta scan to 1 day of entries. For high-volume accounts (businesses), 1000-entry threshold prevents large deltas. |
| Balance column vs ledger as source of truth | Balance column (fast) | Ledger (accurate) | Balance column | Both: balance column for speed, ledger for truth | Balance column is the materialized view; ledger is the source of truth. Reconciliation verifies they match. |

---

### Concurrency Control

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Debit concurrency | Pessimistic locking (SELECT FOR UPDATE) | Optimistic locking (version column + retry) | Pessimistic | Pessimistic | Debits fail loudly under contention. Pessimistic locking serializes concurrent debits safely. Optimistic locking causes retry storms on hot accounts. |
| Credit concurrency | Pessimistic locking | No locking needed if credit always succeeds | No lock for pure credits | Pessimistic (shared lock) | Pure credits (top-up) don't need a non-negative check, so a lighter lock is fine. But for simplicity, use the same pessimistic lock pattern for all balance updates. |
| Deadlock prevention | Consistent lock ordering (alphabetical by UUID) | Application-level deadlock retry | Consistent ordering | Consistent ordering + retry | Consistent ordering prevents deadlock. Add retry (max 3 attempts) for rare cases where ordering doesn't help (different code paths). |
| Hot account problem (merchant receives 100 payments/s) | Queue-based serialization | SELECT FOR UPDATE on account | SELECT FOR UPDATE | SELECT FOR UPDATE first, queue if latency exceeds SLA | SELECT FOR UPDATE serializes transactions. Under extreme contention (100+/s), queue incoming payments and process serially. |

---

### Database Choice

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Ledger storage | PostgreSQL | Cassandra | PostgreSQL | PostgreSQL | Cassandra cannot do multi-row atomic transactions. Double-entry bookkeeping requires both entries in one atomic write. PostgreSQL's ACID is non-negotiable for the ledger. |
| Read scaling | Primary only | Read replicas | Read replicas | Read replicas | Balance history queries (for display, reporting) are read-heavy. Read replicas offload the primary. Balance authorization reads MUST use primary (no stale reads). |
| Historical archive | PostgreSQL | S3 / cold storage | PostgreSQL | PostgreSQL + S3 archive | Keep 2 years in hot PostgreSQL. Archive older entries to S3 (queryable via Athena). Reduces table size and cost. |

---

### Reserve / Release Pattern

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Reservation tracking | Separate `reserved` column in accounts | Reservation rows in a separate table | Reserved column | Reserved column | Column-level tracking is simpler. Separate table adds a join on every balance read. |
| Reservation expiry | Background job every 5 min | On-demand check at authorization | Background job | Background job | On-demand expiry check adds a query to every authorization. Background job keeps the DB clean proactively. |
| Partial reservation confirm (pre-auth vs final) | Adjust: debit final_amount, release (reserved - final_amount) | Debit full reserved amount then credit the difference | Adjust in one step | Adjust in one step | One-step adjustment is cleaner and produces the correct ledger entries (CONFIRM for actual amount, RELEASE for the difference). |

---

### Caching Strategy

| Decision | Option A | Option B | Simpler Option | Recommended for NeoBank | Reason |
|----------|----------|----------|----------------|------------------------|--------|
| Balance for display | Redis cache (5-min TTL) | Always read from DB | Redis cache | Redis cache | Reading balance from DB on every app home screen refresh is unnecessary DB load. 5-minute stale balance for display is acceptable (always show "as of" timestamp). |
| Balance for authorization | Always from primary DB (no cache) | Read from Redis | Primary DB | Primary DB | Authorization decisions MUST use current balance. Stale Redis balance = potential double-spend. Never use cache for authorization. |
| Cache invalidation | Write-through (update Redis on every balance write) | TTL-only expiry | TTL-only | Write-through + TTL | Write-through ensures cache is fresh after updates. TTL is fallback for cases where write-through fails. |

---

## CAP Theorem Positioning

**Wallet / Balance = CP (Consistency + Partition Tolerance)**

- Balance updates MUST be strongly consistent. A user's balance after a debit must reflect the debit on any subsequent read used for authorization.
- During a network partition, if the primary PostgreSQL is unreachable: return 503. Do NOT accept writes to a replica (would diverge from primary).
- The tradeoff: brief unavailability during partition vs. risk of double-spend. Always choose brief unavailability.
- PostgreSQL multi-AZ with <30s failover means availability loss is minimal.

**Where we relax consistency:**
- Balance display (app UI): Redis cache, up to 5 minutes stale. Acceptable — users see approximately current balance, not stale authorization data.
- Balance history queries: read replica, may be a few seconds behind primary. Acceptable.

---

## What Breaks Under High Load

| Component | Failure Mode | Load Trigger | Mitigation |
|-----------|-------------|-------------|------------|
| PostgreSQL Primary | Lock contention on hot accounts | Many concurrent payments to same merchant | Queue incoming payments to hot accounts; batch processing; connection pooling via PgBouncer |
| PostgreSQL Primary | Connection pool exhaustion | Spike in payment volume | PgBouncer; reduce transaction duration; fast indexing |
| Ledger table | Write throughput limit | 10K balance updates/s | Partition ledger by account_id range or by month; batched writes for non-time-sensitive ledger entries |
| Snapshot Job | Long-running job blocks vacuum | Large accounts (millions of entries) | Run snapshot job during off-peak hours; limit rows processed per run; incremental snapshots |
| Redis cache | Memory eviction | Large user base | Generous memory allocation; dedicate cluster to balance cache; cache only recently active accounts |
| Reservation Expiry Job | Slow when millions of expired reservations | Peak auth then sudden decline | Index on (status, expires_at); process in batches |

---

## Overengineering Callouts

### What would be overengineering here and why:

1. **Event Sourcing as the primary balance store**
   Overengineering because: The ledger IS the event store. The `accounts` table is the projection. This is double-entry bookkeeping — a simpler form of the same concept. Full Event Sourcing adds projection rebuild complexity and eventual read consistency for no additional benefit.

2. **Cassandra for the ledger**
   Overengineering because: Cassandra cannot execute multi-row atomic transactions. Double-entry requires both entries in one atomic write. PostgreSQL is the correct tool.

3. **Separate read service with CQRS**
   Overengineering because: PostgreSQL read replicas give the same benefit (separate read path) with a fraction of the complexity. CQRS would require maintaining two data models and a synchronization pipeline.

4. **Microservices for debit and credit separately**
   Overengineering because: Debit and credit are a single atomic operation — splitting them into services means they'd need a distributed transaction (Saga), which is more complex than keeping them in the same service and DB transaction.

5. **Real-time balance aggregation across currencies in a single "total" column**
   Overengineering because: Total balance in a reference currency depends on the current FX rate, which changes constantly. Computing this at query time (balance_GBP + balance_EUR × GBP/EUR_rate) is correct. Pre-computing it would require FX rate change triggers.

---

## Fintech-Specific Tradeoffs

### Strong Consistency is Non-Negotiable for Debit Authorization
- If you read a stale balance (from a replica or cache) for the authorization check, a user can spend money they don't have
- Example: balance = 100 (actual). Balance = 150 (stale cache from 30 seconds ago). Two concurrent purchases of £80 both pass the balance check. Net debit: £160 > £100 available.
- Decision: ALL debit authorization reads from the PostgreSQL primary. No exceptions.

### Ledger Immutability is Both a Security and Regulatory Requirement
- No UPDATE or DELETE on ledger_entries
- Corrections done via reversal entries (new positive CREDIT entry that offsets a DEBIT)
- This provides a complete, tamper-evident audit trail
- PostgreSQL: enforce via REVOKE UPDATE, DELETE ON ledger_entries FROM wallet_service_user
- Any attempt to modify ledger entries should generate a security alert

### Reconciliation is Mandatory
- The `accounts.balance` column is a materialized view of the ledger
- A bug could cause them to diverge (the balance column shows X, the ledger sums to Y)
- Nightly reconciliation job: `SELECT account_id, balance, SUM(ledger) FROM accounts JOIN ledger ... GROUP BY account_id HAVING balance != SUM(ledger)`
- Any discrepancy is a P0 incident — must be investigated and corrected

### Balance Precision and Currency Minor Units
- Always store amounts as integers in the currency's minor unit
- GBP: pence (100 pence = £1)
- USD: cents (100 cents = $1)
- JPY: yen (no minor unit — 1 yen = 1 unit)
- The precision is defined by ISO 4217 for each currency
- Conversion at API boundary: `display_amount = minor_unit_amount / 10^currency_exponent`
