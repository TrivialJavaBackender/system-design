# Wallet / Balance — Diagrams

## 1. System Context Diagram (C4)

```mermaid
C4Context
    title Wallet / Balance — System Context

    Person(user, "NeoBank User", "Checks balance, makes payments")

    System(wallet, "Wallet Service", "Manages account balances using double-entry ledger")

    System_Ext(payment, "Payment Service", "Initiates debits and credits")
    System_Ext(fx, "FX Service", "Initiates currency exchange debits/credits")
    System_Ext(topup, "Top-up Service", "Credits accounts from external funding sources")
    System_Ext(limits, "Limits Service", "Reads spendable balance for limit enforcement")
    System_Ext(notification, "Notification Service", "Notified of balance changes")

    Rel(payment, wallet, "Debit + Credit (internal transfer)", "REST internal")
    Rel(payment, wallet, "Reserve + Confirm (card auth)", "REST internal")
    Rel(fx, wallet, "FX transfer (debit one currency, credit another)", "REST internal")
    Rel(topup, wallet, "Credit account", "REST internal")
    Rel(limits, wallet, "Read spendable balance", "REST internal")
    Rel(wallet, notification, "Balance change events", "SQS async")
```

## 2. Component Diagram

```mermaid
graph TB
    subgraph Callers["Calling Services"]
        PS["Payment Service"]
        FXS["FX Service"]
        TUS["Top-up Service"]
    end

    subgraph WalletService["Wallet Service"]
        WS["Wallet API<br/>(debit, credit, reserve, release)"]
        IK["Idempotency<br/>Check"]
        BAL["Balance<br/>Calculator"]
        LOCK["Lock Manager<br/>(SELECT FOR UPDATE)"]
        LE["Ledger Entry<br/>Writer"]
    end

    subgraph DataLayer["Data Layer"]
        PG_W[("PostgreSQL Primary<br/>(accounts, ledger_entries, snapshots)<br/>WRITES")]
        PG_R[("PostgreSQL Read Replica<br/>READS — history, reporting")]
        Redis[("Redis<br/>Balance display cache<br/>NOT used for authorization")]
    end

    subgraph Background["Background Jobs"]
        SNAP["Snapshot Job<br/>(daily)"]
        RECON["Reconciliation Job<br/>(nightly)"]
        EXPIRE["Reservation Expiry<br/>(every 5 min)"]
    end

    subgraph Downstream["Downstream"]
        SQS["SQS"]
        NS["Notification Service"]
    end

    PS --> WS
    FXS --> WS
    TUS --> WS

    WS --> IK
    WS --> LOCK
    IK --> PG_W
    LOCK --> PG_W
    WS --> LE
    LE --> PG_W
    WS --> BAL
    BAL --> PG_W
    BAL -.reads.-> PG_R

    WS --> Redis
    WS --> SQS
    SQS --> NS

    SNAP --> PG_W
    RECON --> PG_W
    RECON -.reads.-> PG_R
    EXPIRE --> PG_W
```

## 3. Sequence Diagram — Happy Path (Internal Transfer)

```mermaid
sequenceDiagram
    participant PS as Payment Service
    participant WS as Wallet Service
    participant DB as PostgreSQL (Primary)
    participant Redis as Redis Cache
    participant SQS as SQS

    PS->>WS: POST /internal/wallets/transfer<br/>{from: acc_A, to: acc_B, amount: 1050, payment_id: pay_X}

    WS->>DB: SELECT id FROM ledger_entries WHERE payment_id=pay_X LIMIT 1
    DB-->>WS: Empty (not processed yet)

    WS->>DB: BEGIN TRANSACTION

    WS->>DB: SELECT id, balance, reserved, status FROM accounts<br/>WHERE id IN (acc_A, acc_B) ORDER BY id FOR UPDATE
    DB-->>WS: acc_A: {balance: 50000, status: ACTIVE}<br/>acc_B: {balance: 10000, status: ACTIVE}

    WS->>WS: Validate: acc_A.balance (50000) >= amount (1050) ✓

    WS->>DB: UPDATE accounts SET balance = 50000 - 1050 = 48950 WHERE id = acc_A
    WS->>DB: UPDATE accounts SET balance = 10000 + 1050 = 11050 WHERE id = acc_B

    WS->>DB: INSERT ledger_entries<br/>(account_id=acc_A, DEBIT, amount=1050, running_balance=48950, tx_id=tx_1)
    WS->>DB: INSERT ledger_entries<br/>(account_id=acc_B, CREDIT, amount=1050, running_balance=11050, tx_id=tx_1)

    WS->>DB: COMMIT ✓

    WS->>Redis: SET balance:acc_A "48950" EX 300
    WS->>Redis: SET balance:acc_B "11050" EX 300

    WS->>SQS: Publish BALANCE_UPDATED event (async)

    WS-->>PS: {transaction_id: tx_1, from_balance: 48950, to_balance: 11050}
```

## 4. Sequence Diagram — Concurrent Debit (Race Condition)

```mermaid
sequenceDiagram
    participant Tx1 as Transaction 1<br/>(Payment A)
    participant Tx2 as Transaction 2<br/>(Payment B)
    participant DB as PostgreSQL

    Note over Tx1,Tx2: Both try to debit £400 from account with balance £500

    Tx1->>DB: BEGIN
    Tx2->>DB: BEGIN

    Tx1->>DB: SELECT balance FROM accounts WHERE id=acc_X FOR UPDATE
    Note over DB: Tx1 acquires row lock on acc_X

    Tx2->>DB: SELECT balance FROM accounts WHERE id=acc_X FOR UPDATE
    Note over DB: Tx2 BLOCKS — waiting for Tx1 to release lock

    DB-->>Tx1: balance = 500 ✓ (sufficient)
    Tx1->>DB: UPDATE accounts SET balance = 500 - 400 = 100 WHERE id = acc_X
    Tx1->>DB: COMMIT ✓
    Note over DB: Lock released

    DB-->>Tx2: balance = 100 (Tx1's committed write is now visible)
    Note over Tx2: 100 < 400 — insufficient funds!
    Tx2->>DB: ROLLBACK
    Tx2-->>Tx2: Return 422 INSUFFICIENT_FUNDS

    Note over Tx1,Tx2: Result: Tx1 succeeds, Tx2 fails safely. Balance never goes negative ✓
```

## 5. Sequence Diagram — Card Authorization Reserve/Confirm Flow

```mermaid
sequenceDiagram
    participant PS as Payment Service
    participant WS as Wallet Service
    participant DB as PostgreSQL

    Note over PS,WS: Step 1: Card Authorization — Reserve funds

    PS->>WS: POST /wallets/reserve<br/>{account_id: acc_X, amount: 2500, payment_id: pay_Y}

    WS->>DB: BEGIN
    WS->>DB: SELECT balance, reserved FROM accounts WHERE id=acc_X FOR UPDATE
    DB-->>WS: {balance: 50000, reserved: 5000, spendable: 45000}

    WS->>WS: Check: spendable (45000) >= amount (2500) ✓
    WS->>DB: UPDATE accounts SET reserved = 5000 + 2500 = 7500 WHERE id = acc_X
    WS->>DB: INSERT ledger_entries (RESERVE, amount=2500, ...)
    WS->>DB: COMMIT

    WS-->>PS: {reservation_id: rsv_1, spendable: 42500}

    Note over PS,WS: [Hours later] Step 2: Clearing — Confirm reservation

    PS->>WS: POST /wallets/confirm-reserve<br/>{reservation_id: rsv_1, final_amount: 2300}
    Note over PS: Final amount (2300) < reserved (2500) — user gets £2 back

    WS->>DB: BEGIN
    WS->>DB: SELECT account_id, amount FROM reservations WHERE id=rsv_1 FOR UPDATE
    DB-->>WS: {account_id: acc_X, amount: 2500}

    WS->>DB: UPDATE accounts<br/>SET balance = 50000 - 2300 = 47700,<br/>reserved = 7500 - 2500 = 5000<br/>WHERE id = acc_X
    WS->>DB: INSERT ledger_entries (CONFIRM_RESERVE, amount=2300, ...) -- actual charge
    WS->>DB: INSERT ledger_entries (RELEASE, amount=200, ...)  -- £2 released back
    WS->>DB: COMMIT

    WS-->>PS: {balance: 47700, reserved: 5000}
```

## 6. Data Flow Diagram — Balance Lifecycle

```mermaid
flowchart TD
    subgraph Credits["Credit Events"]
        C1["Top-up from bank card"]
        C2["Incoming transfer"]
        C3["FX exchange credit"]
        C4["Refund / reversal"]
    end

    subgraph Debits["Debit Events"]
        D1["Outgoing transfer"]
        D2["Card payment (confirm)"]
        D3["FX exchange debit"]
        D4["Withdrawal"]
    end

    subgraph Ledger["Ledger (Append-Only)"]
        LE["ledger_entries<br/>(CREDIT/DEBIT/RESERVE/RELEASE)"]
    end

    subgraph AccountState["Account State"]
        ACC["accounts table<br/>(balance, reserved)"]
        SNAP["balance_snapshots<br/>(periodic checkpoints)"]
    end

    subgraph Reads["Balance Reads"]
        CURRENT["Current balance<br/>(account.balance direct read)"]
        HISTORICAL["Historical balance<br/>(snapshot + delta SUM)"]
        DISPLAY["Display cache<br/>(Redis, 5-min TTL, not for auth)"]
    end

    C1 & C2 & C3 & C4 --> LE
    D1 & D2 & D3 & D4 --> LE

    LE --> ACC
    ACC --> SNAP

    ACC --> CURRENT
    SNAP & LE --> HISTORICAL
    CURRENT --> DISPLAY
```
