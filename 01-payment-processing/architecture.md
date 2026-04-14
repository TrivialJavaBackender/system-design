# Payment Processing — Architecture

## Functional Requirements

- Users can initiate transfers between NeoBank accounts (internal)
- Users can make card payments at merchants via Visa/Mastercard (external)
- Payments must be idempotent — duplicate requests return the same result
- Users can view payment history and status
- Payment status transitions: PENDING → AUTHORIZED → CLEARED → SETTLED (or FAILED)
- Refunds are supported (reverse payment flow)
- All payments generate an immutable audit log entry

## Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| DAU | 10M users |
| Peak RPS (authorization) | 10,000 RPS |
| Peak RPS (internal transfer) | 3,000 RPS |
| Authorization P99 latency | < 300ms |
| Internal transfer P99 latency | < 500ms |
| Availability | 99.99% (four nines) for payment flow |
| Durability | Zero financial data loss |
| Consistency | Strong consistency for balance updates |
| Idempotency window | 24 hours |

## High-Level Architecture

```mermaid
graph TB
    Client["Mobile App / Web"]
    GW["API Gateway<br/>(Auth, Rate Limiting, TLS)"]
    PS["Payment Service<br/>(orchestrator)"]
    LS["Limits Service<br/>(velocity checks)"]
    FD["Fraud Detection<br/>(async scoring)"]
    WS["Wallet Service<br/>(balance management)"]
    NS["Notification Service<br/>(async)"]
    DB[("PostgreSQL<br/>(payments, audit)")]
    WDB[("PostgreSQL<br/>(ledger, accounts)")]
    Q["SQS<br/>(async events)"]
    CN["Card Network<br/>(Visa / Mastercard)"]
    VAULT["Card Vault<br/>(PAN tokenization)"]

    Client --> GW
    GW --> PS
    PS --> LS
    PS --> WS
    PS --> VAULT
    PS --> CN
    PS --> DB
    PS --> Q
    WS --> WDB
    Q --> FD
    Q --> NS
```

## Component Breakdown

### API Gateway
**Responsibility:** TLS termination, JWT validation, rate limiting (per user), routing.
**Why separate:** Cross-cutting concern — keeps auth logic out of business services. Can be a managed service (AWS API Gateway, Kong).

### Payment Service
**Responsibility:** Orchestrates the payment flow — validates request, checks limits, debits/credits via Wallet Service, calls card network for card payments, publishes events.
**Why one service:** All payment logic is cohesive. Splitting into sub-services adds coordination complexity without benefit at this scale.

### Wallet Service
**Responsibility:** Balance reads/writes using double-entry ledger. Enforces non-negative balance constraint. Handles currency.
**Why separate from Payment Service:** Balance management has independent scaling needs (read-heavy) and is reused by other domains (FX, card top-up).

### Limits Service
**Responsibility:** Velocity checks and spend limit enforcement. Read-heavy with Redis caching.
**Why separate:** Different scaling profile (read-heavy, Redis-backed), different ownership, reused by multiple payment flows.

### Card Vault
**Responsibility:** Tokenizes PANs (card numbers). Stores PAN→token mapping. PCI-DSS scoped.
**Why separate:** PCI-DSS compliance requires network isolation of card data. No business logic — pure security boundary.

### Notification Service
**Responsibility:** Sends push/email/SMS on payment events. Async.
**Why async via SQS:** Payment success must not wait for notification delivery. Decouples delivery guarantees.

## Data Models

### payments table
```sql
CREATE TABLE payments (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    idempotency_key  UUID NOT NULL,
    type             VARCHAR(20) NOT NULL,  -- INTERNAL, CARD_PAYMENT, REFUND
    from_account_id  UUID REFERENCES accounts(id),
    to_account_id    UUID REFERENCES accounts(id),
    amount           BIGINT NOT NULL CHECK (amount > 0),  -- minor units
    currency         CHAR(3) NOT NULL,
    status           VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    -- PENDING, AUTHORIZED, CLEARED, SETTLED, FAILED, REVERSED
    failure_reason   VARCHAR(100),
    merchant_id      UUID,
    card_token       VARCHAR(64),  -- tokenized PAN, not raw card number
    card_network_ref VARCHAR(64),  -- Visa/MC authorization code
    metadata         JSONB,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    settled_at       TIMESTAMPTZ
);

CREATE UNIQUE INDEX idx_payments_idempotency ON payments(idempotency_key);
CREATE INDEX idx_payments_account_created ON payments(from_account_id, created_at DESC);
CREATE INDEX idx_payments_status ON payments(status) WHERE status IN ('PENDING', 'AUTHORIZED');
```

### payment_events table (immutable audit log)
```sql
CREATE TABLE payment_events (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_id  UUID NOT NULL REFERENCES payments(id),
    event_type  VARCHAR(50) NOT NULL,
    -- PAYMENT_INITIATED, LIMIT_CHECKED, FRAUD_CHECKED, AUTHORIZED,
    -- CLEARED, SETTLED, FAILED, REVERSED
    actor       VARCHAR(50) NOT NULL,  -- service name that generated event
    payload     JSONB NOT NULL,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- No UPDATE or DELETE on this table — append-only
CREATE INDEX idx_payment_events_payment ON payment_events(payment_id, created_at);
```

### outbox table (reliable event publishing)
```sql
CREATE TABLE payment_outbox (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_id   UUID NOT NULL,
    event_type   VARCHAR(50) NOT NULL,
    payload      JSONB NOT NULL,
    published    BOOLEAN NOT NULL DEFAULT FALSE,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_outbox_unpublished ON payment_outbox(created_at) WHERE published = FALSE;
```

## API Design

### POST /v1/payments — Initiate internal transfer
```
POST /v1/payments
Authorization: Bearer {jwt}
Idempotency-Key: {uuid}  ← REQUIRED

Request:
{
  "from_account_id": "acc_01HXYZ123",
  "to_account_id":   "acc_01HXYZ456",
  "amount":          1050,          // £10.50 in pence
  "currency":        "GBP",
  "reference":       "Dinner split"
}

Response 201:
{
  "payment_id": "pay_01HXYZ789",
  "status":     "COMPLETED",
  "amount":     1050,
  "currency":   "GBP",
  "created_at": "2024-01-15T10:30:00Z"
}

Response 200 (duplicate idempotency key — return same result):
{ same as above }

Response 422:
{
  "error": "INSUFFICIENT_FUNDS",
  "message": "Account balance insufficient for this transfer"
}

Response 429:
{
  "error": "LIMIT_EXCEEDED",
  "message": "Daily transfer limit of £10,000 reached"
}
```

### POST /v1/card-payments/authorize — Card authorization
```
POST /v1/card-payments/authorize
Authorization: Bearer {service-to-service-jwt}
Idempotency-Key: {uuid}

Request (from card network adapter):
{
  "card_token":      "tok_01HXYZ",
  "merchant_id":     "mer_01HXYZ",
  "amount":          2500,
  "currency":        "GBP",
  "network_ref":     "VIS-20240115-ABC123"
}

Response 200:
{
  "authorization_code": "AUTH-789XYZ",
  "approved":           true,
  "available_balance":  47500
}

Response 200 (declined):
{
  "approved":       false,
  "decline_reason": "INSUFFICIENT_FUNDS"  // or LIMIT_EXCEEDED, FRAUD_SUSPECTED
}
```

### GET /v1/payments/{payment_id} — Get payment status
```
GET /v1/payments/pay_01HXYZ789
Authorization: Bearer {jwt}

Response 200:
{
  "payment_id":  "pay_01HXYZ789",
  "status":      "SETTLED",
  "amount":      1050,
  "currency":    "GBP",
  "from":        { "account_id": "acc_01HXYZ123", "name": "John Smith" },
  "to":          { "account_id": "acc_01HXYZ456", "name": "Jane Doe" },
  "reference":   "Dinner split",
  "created_at":  "2024-01-15T10:30:00Z",
  "settled_at":  "2024-01-16T09:00:00Z"
}
```

## Step-by-Step Request Flow (Internal Transfer)

```
1. Client sends POST /v1/payments with Idempotency-Key header

2. API Gateway:
   a. Validates JWT — extracts user_id
   b. Checks rate limit (per user)
   c. Routes to Payment Service

3. Payment Service — idempotency check:
   SELECT id, status FROM payments WHERE idempotency_key = $1
   If found AND status != FAILED → return existing result
   If found AND status = FAILED → allow retry

4. Payment Service — validate request:
   - from_account belongs to authenticated user
   - currency is valid
   - amount > 0

5. Payment Service — check limits (sync call to Limits Service):
   POST /internal/v1/limits/check
   { user_id, amount, currency, type: "TRANSFER" }
   → 200 OK or 429 LIMIT_EXCEEDED

6. Payment Service — begin DB transaction:
   INSERT INTO payments (..., status='PENDING') RETURNING id
   INSERT INTO payment_outbox (payment_id, event_type='PAYMENT_INITIATED', ...)

7. Payment Service — debit and credit via Wallet Service (sync call):
   POST /internal/v1/wallets/transfer
   { from_account_id, to_account_id, amount, currency, payment_id }
   Wallet Service executes atomically:
     UPDATE accounts SET balance = balance - $amount WHERE id = $from AND balance >= $amount
     UPDATE accounts SET balance = balance + $amount WHERE id = $to
     INSERT INTO ledger_entries (two rows — debit + credit)

8. Payment Service — update payment status:
   UPDATE payments SET status='COMPLETED' WHERE id = $payment_id
   INSERT INTO payment_outbox (event_type='PAYMENT_COMPLETED', ...)
   COMMIT

9. Outbox poller (async, separate process):
   Reads unpublished outbox rows → publishes to SQS → marks published=true

10. SQS consumers (async):
    - Notification Service: sends push notification to both users
    - Fraud Detection: scores transaction for pattern analysis
    - Limits Service: updates velocity counters

11. Payment Service returns 201 to client
```

## Step-by-Step Request Flow (Card Authorization)

```
1. Merchant terminal → Visa/MC network → NeoBank card issuing API adapter

2. Card Vault: decode card token → get card metadata (account_id, user_id)

3. Fraud Service (sync, <50ms budget): real-time rule scoring
   → APPROVE or DECLINE

4. Limits Service (sync, <20ms): check spend limits
   → APPROVE or DECLINE

5. Wallet Service (sync): check balance and reserve amount
   UPDATE accounts 
   SET balance = balance - $amount, reserved = reserved + $amount 
   WHERE id = $account_id AND balance - reserved >= $amount

6. Payment Service: record authorization
   INSERT INTO payments (status='AUTHORIZED', card_network_ref=..., ...)

7. Return authorization code to card network (<300ms total)

8. [Later] Clearing: card network sends clearing file
   Payment Service matches clearing to authorization, updates status='CLEARED'

9. [Later] Settlement: bank-to-bank funds transfer
   Payment Service marks status='SETTLED', releases reserved amount
```

## Security

### Authentication
- All client requests require a JWT bearer token issued by the auth service
- Token is validated at the API Gateway (signature + expiry check)
- Tokens contain: `user_id`, `device_id`, `scopes`, `exp`

### Authorization
- Payment Service verifies `from_account_id` belongs to the authenticated `user_id`
- Service-to-service calls use separate signed tokens (not user JWTs)

### Encryption
- All traffic encrypted with TLS 1.3
- Payment data encrypted at rest using AES-256
- Card numbers (PANs) NEVER stored in application databases — tokenized via Card Vault
- Card Vault is a separate PCI-DSS scoped network segment

### PCI-DSS Compliance
- Card Vault is the only component that handles raw PANs
- Network segmentation: Card Vault in isolated VPC with strict ingress/egress rules
- All access to Card Vault is logged
- Quarterly penetration testing on card-processing components

### Idempotency
- `Idempotency-Key` is a UUID sent by the client
- Stored with a UNIQUE constraint in the payments table
- On duplicate key: return the stored response without re-executing
- TTL: 24 hours (after which a new request with the same key is treated as new)
- This makes retry-safe: clients can safely retry on network failure
