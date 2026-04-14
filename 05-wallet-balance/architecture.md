# Wallet / Balance — Architecture

## Functional Requirements

- Users can view their current balance per currency
- Debits and credits are atomic — both succeed or both fail
- Non-negative balance constraint enforced (no overdraft without explicit feature)
- Funds can be reserved (card authorization) and released or confirmed
- Historical balance at any past timestamp is queryable
- Audit trail: every balance change has an immutable ledger entry
- Multi-currency: each currency is a separate sub-wallet

## Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Active users | 40M |
| Peak balance updates | 10,000/s |
| Balance read P99 | < 50ms |
| Balance write P99 | < 200ms |
| Availability | 99.99% |
| Consistency | Strong (CP) — zero tolerance for negative balances |
| Durability | Zero financial data loss |
| Ledger retention | 7 years (regulatory) |

## High-Level Architecture

```mermaid
graph TB
    PS["Payment Service<br/>(orchestrator)"]
    FX["FX Service<br/>(orchestrator)"]
    WS["Wallet Service<br/>(balance management)"]
    DB[("PostgreSQL<br/>(accounts, ledger, snapshots)")]
    RR[("Read Replica<br/>(balance reads, history)")]
    Redis["Redis<br/>(balance cache — reads only)"]
    SNAP["Snapshot Job<br/>(background, daily)"]
    RECON["Reconciliation Job<br/>(background, nightly)"]
    NS["Notification Service<br/>(async, via SQS)"]

    PS --> WS
    FX --> WS
    WS --> DB
    WS --> Redis
    WS -.reads.-> RR
    SNAP --> DB
    RECON --> DB
    WS --> NS
```

## Component Breakdown

### Wallet Service
**Responsibility:** All balance operations — read, debit, credit, reserve, release, historical query. The single source of truth for money in/out.
**Why one service:** All balance logic must be co-located — splitting into read/write services adds coordination complexity. Debit and credit must be in the same transaction.

### PostgreSQL (Primary)
**Responsibility:** All writes — debit, credit, reserve, snapshot. ACID guarantees atomic debit+credit.

### Read Replica
**Responsibility:** Balance history queries, reporting, reconciliation reads. Offloads the primary.

### Redis (Balance Cache)
**Responsibility:** Cache current balances for display (not for authorization). Balance shown in the app UI can be up to a few seconds stale — acceptable for display, NOT for pre-authorization checks.
**Cache invalidation:** Invalidate (or update) on every balance write. If cache miss → read from DB.

### Snapshot Job
**Responsibility:** Periodically computes and stores account balance snapshots so future balance reads don't scan the full ledger history.

### Reconciliation Job
**Responsibility:** Nightly job that verifies `snapshot + sum(entries since snapshot) = current_balance` for all accounts. Detects and alerts on any discrepancy.

## Data Models

### accounts table
```sql
CREATE TABLE accounts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL,
    currency        CHAR(3) NOT NULL,
    balance         BIGINT NOT NULL DEFAULT 0 CHECK (balance >= 0),
    reserved        BIGINT NOT NULL DEFAULT 0 CHECK (reserved >= 0),
    -- balance = available balance (not including reserved)
    -- reserved = funds locked for pending card authorizations
    -- spendable = balance - reserved
    status          VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    -- ACTIVE, FROZEN, CLOSED
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, currency)
);

CREATE INDEX idx_accounts_user ON accounts(user_id);
```

### ledger_entries table (immutable — no UPDATE or DELETE)
```sql
CREATE TABLE ledger_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    account_id      UUID NOT NULL REFERENCES accounts(id),
    entry_type      VARCHAR(20) NOT NULL,
    -- DEBIT, CREDIT, RESERVE, RELEASE, CONFIRM_RESERVE
    amount          BIGINT NOT NULL CHECK (amount > 0),  -- always positive
    running_balance BIGINT NOT NULL,                     -- balance after this entry
    payment_id      UUID,                                -- reference to payment
    transaction_id  UUID NOT NULL,                       -- groups debit+credit pairs
    description     VARCHAR(200),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Partition by year for efficient historical queries
CREATE INDEX idx_ledger_account_created ON ledger_entries(account_id, created_at DESC);
CREATE INDEX idx_ledger_payment ON ledger_entries(payment_id) WHERE payment_id IS NOT NULL;
```

### balance_snapshots table
```sql
CREATE TABLE balance_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    account_id      UUID NOT NULL REFERENCES accounts(id),
    balance         BIGINT NOT NULL,
    reserved        BIGINT NOT NULL,
    snapshot_at     TIMESTAMPTZ NOT NULL,
    entry_id        UUID NOT NULL REFERENCES ledger_entries(id),
    -- ID of the last ledger entry at snapshot time
    -- Balance query: snapshot.balance + SUM(entries WHERE id > snapshot.entry_id)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_snapshots_account_time ON balance_snapshots(account_id, snapshot_at DESC);
```

## API Design

### GET /internal/v1/wallets/{user_id}/balance — Get current balance
```
GET /internal/v1/wallets/usr_01HXYZ/balance?currency=GBP
Authorization: Bearer {service-jwt}

Response 200:
{
  "account_id":   "acc_01HXYZ",
  "user_id":      "usr_01HXYZ",
  "currency":     "GBP",
  "balance":      47500,      // minor units — £475.00 available
  "reserved":     2500,       // reserved for pending card auth
  "spendable":    45000,      // balance - reserved
  "updated_at":   "2024-01-15T10:29:55Z"
}
```

### POST /internal/v1/wallets/transfer — Atomic internal transfer
```
POST /internal/v1/wallets/transfer
Authorization: Bearer {service-jwt}
Idempotency-Key: {uuid}

Request:
{
  "from_account_id": "acc_01HXYZ",
  "to_account_id":   "acc_01HABC",
  "amount":          1050,
  "currency":        "GBP",
  "payment_id":      "pay_01HXYZ",
  "description":     "Transfer from John to Jane"
}

Response 200:
{
  "transaction_id": "tx_01HXYZ",
  "from_balance":   46450,  // new available balance
  "to_balance":     23450   // new available balance
}

Response 422:
{ "error": "INSUFFICIENT_FUNDS", "available": 500, "required": 1050 }
```

### POST /internal/v1/wallets/reserve — Reserve funds (card authorization)
```
POST /internal/v1/wallets/reserve
Authorization: Bearer {service-jwt}

Request:
{
  "account_id":   "acc_01HXYZ",
  "amount":       2500,
  "currency":     "GBP",
  "payment_id":   "pay_01HXYZ",
  "expires_at":   "2024-01-15T11:30:00Z"
}

Response 200:
{
  "reservation_id": "rsv_01HXYZ",
  "balance":        47500,
  "reserved":       5000,     // was 2500, now 5000
  "spendable":      42500
}

Response 422:
{ "error": "INSUFFICIENT_FUNDS" }
```

### POST /internal/v1/wallets/confirm-reserve — Confirm reservation (clearing)
```
POST /internal/v1/wallets/confirm-reserve
Request:
{ "reservation_id": "rsv_01HXYZ", "final_amount": 2300 }
// final_amount may differ from reserved (hotel pre-auth vs actual charge)

Response 200:
{ "transaction_id": "tx_01HXYZ", "balance": 47700, "reserved": 2500 }
// Reservation of 2500 used only 2300 → balance increases by 200 difference
```

## Step-by-Step Request Flow (Debit + Credit — Internal Transfer)

```
1. Payment Service calls POST /internal/v1/wallets/transfer

2. Wallet Service idempotency check:
   SELECT id FROM ledger_entries WHERE payment_id = $payment_id LIMIT 1
   If found → return existing transaction_id

3. Wallet Service begins transaction:
   BEGIN;

4. Lock both accounts (alphabetical order to prevent deadlock):
   SELECT id, balance, reserved, status FROM accounts
   WHERE id IN ($from_id, $to_id)
   ORDER BY id  -- consistent lock order prevents deadlock
   FOR UPDATE;

5. Validate:
   - from_account.status = ACTIVE
   - to_account.status   = ACTIVE
   - from_account.balance >= amount  (available balance check)

6. Debit the source account:
   UPDATE accounts
   SET balance = balance - $amount, updated_at = NOW()
   WHERE id = $from_id;

7. Credit the destination account:
   UPDATE accounts
   SET balance = balance + $amount, updated_at = NOW()
   WHERE id = $to_id;

8. Insert two ledger entries (double-entry bookkeeping):
   INSERT INTO ledger_entries
   (account_id=$from_id, entry_type=DEBIT,  amount=$amount,
    running_balance=from_account.balance - amount, transaction_id=$tx_id, payment_id=...)

   INSERT INTO ledger_entries
   (account_id=$to_id,   entry_type=CREDIT, amount=$amount,
    running_balance=to_account.balance + amount,   transaction_id=$tx_id, payment_id=...)

9. COMMIT;

10. Invalidate Redis balance cache for both accounts

11. Return transaction_id and new balances
```

## Balance Calculation (Snapshot + Delta Pattern)

```sql
-- Get balance at current time (efficient):
WITH latest_snapshot AS (
    SELECT balance, reserved, entry_id, snapshot_at
    FROM balance_snapshots
    WHERE account_id = $account_id
    ORDER BY snapshot_at DESC
    LIMIT 1
),
delta AS (
    SELECT
        SUM(CASE WHEN entry_type IN ('CREDIT', 'RELEASE') THEN amount ELSE 0 END) -
        SUM(CASE WHEN entry_type IN ('DEBIT', 'RESERVE') THEN amount ELSE 0 END) AS net_delta
    FROM ledger_entries
    WHERE account_id = $account_id
    AND id > (SELECT entry_id FROM latest_snapshot)
)
SELECT
    (SELECT balance FROM latest_snapshot) + COALESCE((SELECT net_delta FROM delta), 0) AS current_balance;

-- Get balance at a specific point in time (historical query):
SELECT
    SUM(CASE WHEN entry_type IN ('CREDIT', 'RELEASE') THEN amount ELSE 0 END) -
    SUM(CASE WHEN entry_type IN ('DEBIT', 'RESERVE') THEN amount ELSE 0 END) AS balance_at_time
FROM ledger_entries
WHERE account_id = $account_id
AND created_at <= $target_timestamp;
```

## Security

### Authentication
- Wallet Service is internal only — not accessible via API Gateway
- Service-to-service JWT required (Payment Service, FX Service, etc.)
- User-facing balance reads go through the Payment/Account Service, which calls Wallet Service

### Authorization
- Wallet Service validates that the calling service is authorized for the operation
- Debit authorization: Payment Service must be in the allowlist for debit operations

### Database Security
- Wallet DB is in an isolated network subnet
- Direct client access blocked — only Wallet Service can connect
- All DB credentials managed via secrets manager (rotated regularly)
- `CHECK (balance >= 0)` constraint at DB level — defense in depth against application bugs

### Audit Immutability
- No DELETE or UPDATE on ledger_entries — enforced via table-level permission revocation
- Row-level security: application service has INSERT, SELECT — no UPDATE, no DELETE
- Any attempt to modify a ledger entry is logged as a security event

### Regulatory
- All ledger entries are retained for 7 years (PCI-DSS, local banking regulations)
- Balance data is included in GDPR Subject Access Requests (users can request their full ledger)
- GDPR erasure: cannot delete financial ledger entries — instead, pseudonymize the user_id reference after account closure
