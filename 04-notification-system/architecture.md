# Notification System — Architecture

## Functional Requirements

- Send push, email, and SMS notifications triggered by system events (payments, fraud, OTP, marketing)
- OTP and security notifications must be prioritized over transactional and marketing notifications
- Users can configure notification preferences per type and channel
- Users can opt out of marketing communications (GDPR)
- Duplicate notifications must be prevented
- Failed deliveries are retried with per-channel retry strategies
- Delivery status is trackable per notification

## Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| DAU | 10M users |
| Peak events/s | 10,000 (payment spike) |
| Peak notifications/s | 20,000 (2 notifications per payment — sender + receiver) |
| OTP delivery SLA | < 30 seconds end-to-end |
| Transaction notification SLA | < 5 seconds |
| Marketing notification SLA | < 30 minutes |
| Availability | 99.9% for transactional, 99% for marketing |
| Delivery guarantee | At-least-once per channel (with deduplication) |

## High-Level Architecture

```mermaid
graph TB
    PS["Payment Service"]
    FS["Fraud Service"]
    AS["Auth Service (OTP)"]
    MKT["Marketing Service"]

    SNS["AWS SNS<br/>(event fan-out)"]
    CQ["Critical Queue<br/>(SQS FIFO)<br/>OTP, fraud alerts"]
    TQ["Transactional Queue<br/>(SQS Standard)<br/>Payment confirmations"]
    MQ["Marketing Queue<br/>(SQS Standard)<br/>Promotions, campaigns"]

    NS["Notification Service<br/>(orchestrator)"]
    PREF["Preference Service<br/>(user channel prefs)"]
    TMPL["Template Engine<br/>(in-process)"]

    PUSH["Push Sender<br/>(APNs/FCM)"]
    EMAIL["Email Sender<br/>(SES/SendGrid)"]
    SMS["SMS Sender<br/>(Twilio/Vonage)"]

    NDB[("Notification DB<br/>PostgreSQL<br/>(sent log, dedup)")]
    PREF_DB[("Preferences DB<br/>PostgreSQL")]
    PREF_CACHE["Redis<br/>(preference cache)"]

    PS --> SNS
    FS --> SNS
    AS --> CQ
    MKT --> MQ

    SNS --> CQ
    SNS --> TQ
    SNS --> MQ

    CQ --> NS
    TQ --> NS
    MQ --> NS

    NS --> PREF
    NS --> TMPL
    NS --> NDB
    NS --> PUSH
    NS --> EMAIL
    NS --> SMS

    PREF --> PREF_CACHE
    PREF --> PREF_DB
```

## Component Breakdown

### Notification Service
**Responsibility:** Consumes events from priority queues, checks user preferences, renders templates, routes to channel senders, logs delivery status.
**Why one service:** All notification logic is cohesive. Splitting into separate services per channel would over-complicate for marginal benefit.

### Priority Queues (SQS)
**Why three queues, not one:** If OTP and marketing messages share a queue, a marketing blast backs up the queue and delays OTPs by minutes. Separate queues with dedicated consumers ensure CRITICAL messages process first.
- **Critical Queue (SQS FIFO):** OTP, fraud block notifications, security alerts — FIFO ensures ordering, no marketing messages can jump ahead
- **Transactional Queue (SQS Standard):** Payment confirmations, exchange completions — high throughput
- **Marketing Queue (SQS Standard):** Promotions, campaigns — throttled consumer to control send rate

### Preference Service
**Responsibility:** Stores and caches user preferences (which channels, which notification types). Handles opt-outs.
**Why cached in Redis:** Preference reads happen on every notification. At 20K notifications/s, querying PostgreSQL directly would be a bottleneck. Redis TTL = 5 minutes.

### Template Engine (in-process)
**Responsibility:** Renders notification templates with user-specific data (name, amount, currency).
**Why in-process:** A separate template service adds a network call per notification. Template rendering is CPU-cheap and stateless — keep it in-process.

### Channel Senders (Push, Email, SMS)
**Responsibility:** Platform-specific delivery (APNs for iOS, FCM for Android, SES/SendGrid for email, Twilio for SMS).
**Why separated:** Each channel has different retry strategies, failure modes, and rate limits. Separating them allows independent scaling and failure isolation.

## Data Models

### notifications table (delivery log)
```sql
CREATE TABLE notifications (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    idempotency_key  VARCHAR(128) UNIQUE NOT NULL,  -- event_id + user_id + channel
    user_id          UUID NOT NULL,
    type             VARCHAR(50) NOT NULL,
    -- PAYMENT_SENT, PAYMENT_RECEIVED, OTP, FRAUD_ALERT, CARD_BLOCKED, PROMO
    channel          VARCHAR(20) NOT NULL,           -- PUSH, EMAIL, SMS
    priority         VARCHAR(20) NOT NULL,           -- CRITICAL, TRANSACTIONAL, MARKETING
    template_id      VARCHAR(50) NOT NULL,
    rendered_content TEXT,                           -- final rendered message
    status           VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    -- PENDING, SENT, DELIVERED, FAILED, SKIPPED (user opted out)
    provider_ref     VARCHAR(100),                   -- provider message ID for tracking
    failure_reason   VARCHAR(200),
    retry_count      INTEGER NOT NULL DEFAULT 0,
    send_at          TIMESTAMPTZ,                   -- scheduled send time (for marketing)
    sent_at          TIMESTAMPTZ,
    delivered_at     TIMESTAMPTZ,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_notif_user_created ON notifications(user_id, created_at DESC);
CREATE INDEX idx_notif_status_created ON notifications(status, created_at) WHERE status = 'PENDING';
```

### user_preferences table
```sql
CREATE TABLE user_preferences (
    user_id           UUID NOT NULL,
    notification_type VARCHAR(50) NOT NULL,  -- PAYMENT, FRAUD_ALERT, PROMO, OTP
    channel           VARCHAR(20) NOT NULL,  -- PUSH, EMAIL, SMS
    enabled           BOOLEAN NOT NULL DEFAULT TRUE,
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, notification_type, channel)
);
-- OTP and FRAUD_ALERT cannot be disabled by users (regulatory requirement)
```

### device_tokens table (for push notifications)
```sql
CREATE TABLE device_tokens (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID NOT NULL,
    platform    VARCHAR(10) NOT NULL,    -- IOS, ANDROID
    token       VARCHAR(512) NOT NULL,
    is_active   BOOLEAN NOT NULL DEFAULT TRUE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_used   TIMESTAMPTZ
);

CREATE UNIQUE INDEX idx_tokens_user_platform ON device_tokens(user_id, token);
```

## API Design

### POST /internal/v1/notifications/send — Trigger notification (internal)
```
POST /internal/v1/notifications/send
Authorization: Bearer {service-jwt}

Request:
{
  "idempotency_key": "pay_01HXYZ_usr_456_PUSH",   // event_id + user_id + channel
  "user_id":         "usr_01HXYZ",
  "type":            "PAYMENT_RECEIVED",
  "priority":        "TRANSACTIONAL",
  "channels":        ["PUSH", "EMAIL"],
  "template_id":     "payment_received_v2",
  "template_vars": {
    "amount":      "£10.50",
    "from_name":   "Alice Smith",
    "currency":    "GBP"
  }
}

Response 202 (Accepted — queued for delivery):
{ "notification_ids": ["notif_01HXYZ_PUSH", "notif_01HXYZ_EMAIL"] }

Response 200 (Duplicate idempotency key — already processed):
{ "notification_ids": ["notif_01HXYZ_PUSH", "notif_01HXYZ_EMAIL"] }
```

### GET /v1/notifications — User notification history
```
GET /v1/notifications?limit=20&cursor=notif_01HXYZ
Authorization: Bearer {jwt}

Response 200:
{
  "notifications": [
    {
      "id":          "notif_01HXYZ",
      "type":        "PAYMENT_RECEIVED",
      "title":       "Payment received",
      "body":        "You received £10.50 from Alice Smith",
      "read":        false,
      "created_at":  "2024-01-15T10:30:00Z"
    }
  ],
  "next_cursor": "notif_01HABC"
}
```

### PUT /v1/notifications/preferences — Update user preferences
```
PUT /v1/notifications/preferences
Authorization: Bearer {jwt}

Request:
{
  "preferences": [
    { "type": "PROMO",   "channel": "EMAIL", "enabled": false },
    { "type": "PROMO",   "channel": "PUSH",  "enabled": true  },
    { "type": "PAYMENT", "channel": "SMS",   "enabled": false }
  ]
}

Response 200: { "updated": 3 }
```

## Step-by-Step Flow (Transactional Notification)

```
1. Payment Service publishes event to SNS:
   {
     "event_type": "PAYMENT_COMPLETED",
     "payment_id": "pay_01HXYZ",
     "sender_id":  "usr_123",
     "receiver_id":"usr_456",
     "amount":     1050,
     "currency":   "GBP"
   }

2. SNS routes event to two SQS queues based on type:
   - TRANSACTIONAL queue: receives this event

3. Notification Service consumer picks up message from Transactional queue
   (visibility timeout = 30 seconds)

4. Notification Service determines recipients:
   - sender_id → send "PAYMENT_SENT" notification
   - receiver_id → send "PAYMENT_RECEIVED" notification

5. For each recipient × channel:
   a. Idempotency check:
      SELECT id FROM notifications WHERE idempotency_key = $key
      If found → skip (already processed, SQS retry)

   b. Preference check (Redis → DB fallback):
      GET pref:{user_id}:PAYMENT:PUSH → enabled=true

   c. Template render (in-process):
      "You received £10.50 from John Smith" (for receiver)

   d. Insert notification record (status=PENDING):
      INSERT INTO notifications (idempotency_key, user_id, type, channel, status='PENDING', ...)

   e. Send to channel:
      Push: FCM/APNs API call → provider_ref = FCM message_id
      On success: UPDATE notifications SET status='SENT', provider_ref=..., sent_at=NOW()
      On failure: UPDATE notifications SET retry_count+=1, status='PENDING'
      If retry_count >= 3: UPDATE status='FAILED'

6. SQS message deleted on successful processing
   If processing fails: message becomes visible again after visibility timeout → retry

7. [Optional] Delivery receipt:
   APNs/FCM webhook → POST /internal/delivery-receipt → UPDATE delivered_at
```

## Security

### Authentication
- Notification triggering is internal-only (service-to-service JWT)
- User preference APIs use user JWT
- Device tokens are per-user — validated against user_id at send time

### GDPR Compliance
- Marketing notifications require explicit consent (opt-in model)
- OTP and fraud alerts cannot be opted out (security exceptions)
- Right to erasure: deleting a user soft-deletes all notification history and preference data
- Data retention: notification content deleted after 90 days (retain metadata for audit)

### Rate Limiting
- SMS is rate-limited per user (max 10 SMS per hour per user) to prevent abuse
- Marketing sends are rate-limited at the queue consumer level (controlled throughput)
- OTP SMS: max 5 OTPs per 15 minutes per user (prevent OTP bombing)

### Token Security
- Device tokens (APNs/FCM) stored encrypted at rest
- Expired/invalid tokens detected via provider feedback and cleaned up
- Token rotation: when user changes device, old token is deactivated
