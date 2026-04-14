# Payment Processing — Diagrams

## 1. System Context Diagram (C4)

```mermaid
C4Context
    title Payment Processing — System Context

    Person(user, "NeoBank User", "Initiates transfers and card payments via mobile app")
    Person(merchant, "Merchant", "Receives card payments at POS terminal")

    System(NeoBank, "NeoBank Payment Platform", "Processes internal transfers and card payments")

    System_Ext(visa, "Visa / Mastercard Network", "Routes card authorization and clearing messages")
    System_Ext(acquiring_bank, "Acquiring Bank", "Merchant's bank — receives settlement funds")
    System_Ext(correspondent, "Correspondent Bank", "External bank for cross-bank transfers")

    Rel(user, NeoBank, "Initiates payment", "HTTPS/REST")
    Rel(merchant, visa, "Sends authorization request", "ISO 8583")
    Rel(visa, NeoBank, "Routes card auth", "ISO 8583 / REST")
    Rel(NeoBank, visa, "Responds to auth", "ISO 8583 / REST")
    Rel(NeoBank, acquiring_bank, "Settlement", "SWIFT/SEPA")
    Rel(NeoBank, correspondent, "External transfers", "SWIFT/SEPA")
```

## 2. Component Diagram

```mermaid
graph TB
    subgraph Client["Client Layer"]
        App["Mobile App"]
    end

    subgraph Gateway["Gateway Layer"]
        APIGW["API Gateway<br/>JWT validation, rate limiting"]
    end

    subgraph Core["Core Services"]
        PS["Payment Service<br/>Orchestrator"]
        WS["Wallet Service<br/>Balance + Ledger"]
        LS["Limits Service<br/>Velocity checks"]
        FD["Fraud Service<br/>Real-time scoring"]
        CV["Card Vault<br/>PAN tokenization"]
        NS["Notification Service<br/>Push/Email/SMS"]
    end

    subgraph Data["Data Layer"]
        PDB[("payments DB<br/>PostgreSQL")]
        WDB[("wallets DB<br/>PostgreSQL")]
        RC[("Redis<br/>Limits cache")]
        SQS["SQS<br/>Event queue"]
    end

    subgraph External["External Systems"]
        CN["Card Network<br/>Visa/MC"]
        CAB["Card Auth Adapter<br/>ISO 8583 ↔ REST"]
    end

    App --> APIGW
    APIGW --> PS
    PS --> WS
    PS --> LS
    PS --> FD
    PS --> CV
    PS --> PDB
    PS --> SQS
    WS --> WDB
    LS --> RC
    SQS --> NS
    CN --> CAB
    CAB --> PS
    PS --> CAB
```

## 3. Sequence Diagram — Happy Path (Internal Transfer)

```mermaid
sequenceDiagram
    participant C as Client (App)
    participant GW as API Gateway
    participant PS as Payment Service
    participant LS as Limits Service
    participant WS as Wallet Service
    participant DB as PostgreSQL
    participant SQS as SQS Queue
    participant NS as Notification Service

    C->>GW: POST /v1/payments<br/>Idempotency-Key: uuid-123
    GW->>GW: Validate JWT
    GW->>PS: Forward request

    PS->>DB: SELECT FROM payments WHERE idempotency_key=uuid-123
    DB-->>PS: Not found — proceed

    PS->>LS: POST /internal/limits/check<br/>{user_id, amount, currency}
    LS-->>PS: 200 OK — within limits

    PS->>DB: BEGIN TRANSACTION
    PS->>DB: INSERT payments (status=PENDING)
    PS->>DB: INSERT payment_outbox (PAYMENT_INITIATED)

    PS->>WS: POST /internal/wallets/transfer<br/>{from, to, amount, payment_id}
    WS->>WS: SELECT FOR UPDATE accounts WHERE id IN (from, to)
    WS->>WS: Check from_balance >= amount
    WS->>WS: UPDATE from_account: balance -= amount
    WS->>WS: UPDATE to_account:   balance += amount
    WS->>WS: INSERT ledger_entries (debit + credit rows)
    WS-->>PS: 200 OK

    PS->>DB: UPDATE payments SET status=COMPLETED
    PS->>DB: INSERT payment_outbox (PAYMENT_COMPLETED)
    PS->>DB: COMMIT

    PS-->>GW: 201 Created {payment_id, status: COMPLETED}
    GW-->>C: 201 Created

    Note over PS,SQS: Async — outbox poller runs every 100ms
    PS->>SQS: Publish PAYMENT_COMPLETED event
    SQS->>NS: Consume event
    NS->>NS: Send push notification to both users
```

## 4. Sequence Diagram — Failure Case (Insufficient Funds + Retry)

```mermaid
sequenceDiagram
    participant C as Client (App)
    participant GW as API Gateway
    participant PS as Payment Service
    participant WS as Wallet Service
    participant DB as PostgreSQL

    Note over C: First attempt — insufficient funds
    C->>GW: POST /v1/payments<br/>Idempotency-Key: uuid-123
    GW->>PS: Forward request

    PS->>DB: Idempotency check → not found
    PS->>WS: Transfer {from, to, amount=50000, payment_id}
    WS->>WS: SELECT balance = 20000 — insufficient!
    WS-->>PS: 422 INSUFFICIENT_FUNDS

    PS->>DB: UPDATE payments SET status=FAILED, reason=INSUFFICIENT_FUNDS
    PS->>DB: INSERT payment_events (PAYMENT_FAILED)
    PS-->>GW: 422 Unprocessable Entity
    GW-->>C: 422 {error: INSUFFICIENT_FUNDS}

    Note over C: User tops up, retries with SAME idempotency key
    C->>GW: POST /v1/payments<br/>Idempotency-Key: uuid-123 ← same key

    PS->>DB: SELECT FROM payments WHERE idempotency_key=uuid-123
    DB-->>PS: Found: status=FAILED

    Note over PS: FAILED payments allow retry with same idempotency key
    PS->>WS: Transfer {from, to, amount=50000, payment_id_new}
    WS->>WS: balance = 60000 — sufficient
    WS-->>PS: 200 OK
    PS-->>GW: 201 Created
    GW-->>C: 201 Created ✓
```

## 5. Sequence Diagram — Card Authorization

```mermaid
sequenceDiagram
    participant M as Merchant POS
    participant CN as Card Network (Visa)
    participant CA as Card Auth Adapter
    participant CV as Card Vault
    participant FD as Fraud Service
    participant LS as Limits Service
    participant WS as Wallet Service
    participant PS as Payment Service

    M->>CN: Authorization request (ISO 8583)
    CN->>CA: Route to NeoBank (REST/ISO)

    Note over CA,PS: Must complete in <300ms total

    CA->>CV: Decode card token → account_id
    CV-->>CA: {account_id: acc_123, user_id: usr_456}

    CA->>PS: POST /v1/card-payments/authorize

    par Parallel checks (target: <100ms combined)
        PS->>FD: Score transaction
        FD-->>PS: {score: 0.12, decision: APPROVE}
    and
        PS->>LS: Check limits
        LS-->>PS: {approved: true}
    end

    PS->>WS: Reserve funds
    WS->>WS: UPDATE account SET reserved += amount WHERE balance - reserved >= amount
    WS-->>PS: 200 OK — reserved

    PS->>PS: INSERT payment (status=AUTHORIZED)

    PS-->>CA: {approved: true, auth_code: AUTH-789}
    CA-->>CN: Authorization response
    CN-->>M: APPROVED ✓

    Note over CN,PS: Hours/days later — Clearing
    CN->>CA: Clearing file (batch)
    CA->>PS: POST /v1/card-payments/clear
    PS->>WS: Confirm debit (release reservation → actual debit)
    PS->>PS: UPDATE payment status=CLEARED
```

## 6. Data Flow Diagram

```mermaid
flowchart LR
    subgraph Inbound["Inbound Flows"]
        A1["Internal Transfer<br/>Request"]
        A2["Card Auth<br/>Request (ISO 8583)"]
        A3["Clearing File<br/>(batch, daily)"]
    end

    subgraph Processing["Processing"]
        B1["Idempotency<br/>Check"]
        B2["Limits<br/>Check"]
        B3["Fraud<br/>Scoring"]
        B4["Balance<br/>Update"]
        B5["Payment<br/>Record"]
        B6["Event<br/>Publish"]
    end

    subgraph Storage["Storage"]
        C1[("payments<br/>table")]
        C2[("ledger_entries<br/>table")]
        C3[("payment_events<br/>audit log")]
        C4[("payment_outbox")]
        C5["Redis<br/>limits cache"]
    end

    subgraph Outbound["Outbound Flows"]
        D1["Push Notification"]
        D2["Fraud Analysis"]
        D3["Settlement<br/>Instructions"]
        D4["Reconciliation<br/>Report"]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B5

    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> B5
    B5 --> B6

    B1 -.reads.-> C1
    B2 -.reads.-> C5
    B4 --> C2
    B5 --> C1
    B5 --> C3
    B6 --> C4

    C4 --> D1
    C4 --> D2
    C1 --> D3
    C1 --> D4
```
