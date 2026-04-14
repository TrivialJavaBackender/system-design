# Notification System — Diagrams

## 1. System Context Diagram (C4)

```mermaid
C4Context
    title Notification System — System Context

    Person(user, "NeoBank User", "Receives notifications on mobile app, email, and SMS")

    System(notif, "Notification Platform", "Routes and delivers notifications across channels with priority and deduplication")

    System_Ext(payment, "Payment Service", "Triggers payment notifications")
    System_Ext(fraud, "Fraud Service", "Triggers fraud alerts and card block notifications")
    System_Ext(auth, "Auth Service", "Triggers OTP delivery")
    System_Ext(marketing, "Marketing Service", "Triggers promotional campaigns")
    System_Ext(apns, "Apple Push Notification Service (APNs)", "Delivers iOS push notifications")
    System_Ext(fcm, "Firebase Cloud Messaging (FCM)", "Delivers Android push notifications")
    System_Ext(ses, "AWS SES / SendGrid", "Delivers email")
    System_Ext(sms, "Twilio / Vonage", "Delivers SMS")

    Rel(payment, notif, "PAYMENT_COMPLETED event", "SNS")
    Rel(fraud, notif, "FRAUD_ALERT event", "SQS Critical")
    Rel(auth, notif, "OTP_REQUESTED event", "SQS Critical")
    Rel(marketing, notif, "CAMPAIGN_LAUNCH event", "SQS Marketing")
    Rel(notif, apns, "Push (iOS)", "HTTPS")
    Rel(notif, fcm, "Push (Android)", "HTTPS")
    Rel(notif, ses, "Email", "HTTPS")
    Rel(notif, sms, "SMS", "HTTPS")
    Rel(notif, user, "Delivers notification", "Push/Email/SMS")
```

## 2. Component Diagram

```mermaid
graph TB
    subgraph EventSources["Event Sources"]
        PS["Payment Service"]
        FD["Fraud Service"]
        AUTH["Auth Service"]
        MKT["Marketing Service"]
    end

    subgraph Routing["Event Routing (SNS)"]
        SNS["AWS SNS<br/>Topic: NeoBank-events"]
    end

    subgraph Queues["Priority Queues (SQS)"]
        CQ["Critical Queue<br/>SQS FIFO<br/>OTP, Fraud Alerts<br/>Consumers: 50"]
        TQ["Transactional Queue<br/>SQS Standard<br/>Payments, Exchanges<br/>Consumers: 100"]
        MQ["Marketing Queue<br/>SQS Standard<br/>Campaigns, Promos<br/>Consumers: 20 throttled"]
    end

    subgraph NotifService["Notification Service"]
        NS["Notification Orchestrator"]
        DEDUP["Dedup Check<br/>(DB idempotency_key)"]
        PREF["Preference Check<br/>(Redis cache)"]
        TMPL["Template Renderer<br/>(in-process)"]
    end

    subgraph Senders["Channel Senders"]
        PUSH["Push Sender<br/>(APNs + FCM)"]
        EMAIL["Email Sender<br/>(SES / SendGrid)"]
        SMS_S["SMS Sender<br/>(Twilio)"]
    end

    subgraph DataLayer["Data Layer"]
        NDB[("Notification DB<br/>PostgreSQL")]
        PREF_DB[("Preferences DB<br/>PostgreSQL")]
        REDIS[("Redis<br/>Preference cache")]
    end

    PS --> SNS
    FD --> CQ
    AUTH --> CQ
    MKT --> MQ
    SNS --> TQ
    SNS --> CQ

    CQ --> NS
    TQ --> NS
    MQ --> NS

    NS --> DEDUP
    NS --> PREF
    NS --> TMPL
    NS --> PUSH
    NS --> EMAIL
    NS --> SMS_S

    DEDUP --> NDB
    PREF --> REDIS
    REDIS -.miss.-> PREF_DB
    NS --> NDB
```

## 3. Sequence Diagram — Happy Path (Payment Notification)

```mermaid
sequenceDiagram
    participant PS as Payment Service
    participant SNS as AWS SNS
    participant TQ as Transactional SQS Queue
    participant NS as Notification Service
    participant Redis as Redis (Prefs)
    participant DB as Notification DB
    participant FCM as FCM (Android Push)
    participant SES as AWS SES (Email)

    PS->>SNS: Publish PAYMENT_COMPLETED<br/>{payment_id, sender_id, receiver_id, amount=1050, currency=GBP}

    SNS->>TQ: Route to Transactional queue

    TQ->>NS: Deliver message (visibility timeout=30s)

    Note over NS: Process two notifications: sender + receiver

    NS->>NS: Determine recipients:<br/>sender_id → PAYMENT_SENT<br/>receiver_id → PAYMENT_RECEIVED

    loop For each recipient × channel
        NS->>DB: SELECT id FROM notifications WHERE idempotency_key = 'pay_01HXYZ_usr_456_PUSH'
        DB-->>NS: Not found — proceed

        NS->>Redis: GET pref:usr_456:PAYMENT:PUSH
        Redis-->>NS: "enabled" (cached)

        NS->>NS: Render template: "You received £10.50 from John Smith"

        NS->>DB: INSERT INTO notifications (idempotency_key=..., status=PENDING)

        NS->>FCM: Send push notification<br/>{ token, title, body }
        FCM-->>NS: 200 { message_id: fcm_abc123 }

        NS->>DB: UPDATE notifications SET status=SENT, provider_ref=fcm_abc123, sent_at=NOW()
    end

    NS->>TQ: Delete message (processing complete)
```

## 4. Sequence Diagram — Failure Case (OTP delayed by retry)

```mermaid
sequenceDiagram
    participant AUTH as Auth Service
    participant CQ as Critical Queue (FIFO)
    participant NS as Notification Service
    participant SMS_S as SMS Sender (Twilio)
    participant DB as Notification DB
    participant MQ as Marketing Queue
    participant MKTS as Marketing Consumer

    Note over MQ,MKTS: Marketing campaign in progress — 5M messages in marketing queue
    Note over CQ: Critical queue is SEPARATE — not affected

    AUTH->>CQ: OTP_REQUESTED { user_id, otp_code, phone }
    Note over CQ: FIFO queue — immediate delivery

    CQ->>NS: Deliver OTP message (visibility timeout=15s)
    NS->>NS: Idempotency check → not seen before

    NS->>SMS_S: Send SMS { phone, body: "Your code: 847291" }
    SMS_S--xNS: 503 Service Unavailable (Twilio degraded)

    NS->>DB: UPDATE notifications SET retry_count=1, status=PENDING
    NS--xCQ: Do NOT delete message (let visibility timeout expire)

    Note over NS: After 15s visibility timeout, message reappears in queue

    CQ->>NS: Redeliver OTP message (retry 1)
    NS->>SMS_S: Send SMS (retry 1)
    SMS_S--xNS: 503 again

    NS->>DB: UPDATE retry_count=2

    CQ->>NS: Redeliver OTP message (retry 2)
    NS->>SMS_S: Send SMS (retry 2)
    SMS_S-->>NS: 200 { message_id: sms_xyz }

    NS->>DB: UPDATE status=SENT, sent_at=NOW(), provider_ref=sms_xyz
    NS->>CQ: Delete message ✓

    Note over AUTH: Total time: ~35 seconds — within 30s SLA tight but...
    Note over NS: Alert: OTP retry detected — investigate Twilio degradation
```

## 5. Sequence Diagram — Deduplication (SQS Retry)

```mermaid
sequenceDiagram
    participant TQ as Transactional Queue
    participant NS as Notification Service
    participant DB as Notification DB
    participant FCM as FCM

    TQ->>NS: Deliver message pay_01HXYZ (attempt 1)
    NS->>DB: INSERT idempotency_key = 'pay_01HXYZ_usr_456_PUSH'
    DB-->>NS: 1 row inserted — proceed

    NS->>FCM: Send push notification
    FCM-->>NS: 200 OK (delivered)
    NS->>DB: UPDATE status=SENT

    Note over NS: Network glitch — NS fails to delete SQS message before crash

    TQ->>NS: Redeliver same message pay_01HXYZ (attempt 2, visibility timeout expired)

    NS->>DB: INSERT idempotency_key = 'pay_01HXYZ_usr_456_PUSH'
    DB-->>NS: 0 rows inserted (UNIQUE constraint violation — already processed)

    NS->>NS: Skip — notification already sent
    NS->>TQ: Delete message ✓

    Note over NS: User receives exactly ONE push notification ✓
```

## 6. Data Flow Diagram

```mermaid
flowchart LR
    subgraph Input["Event Inputs"]
        E1["Payment Event"]
        E2["Fraud Alert"]
        E3["OTP Request"]
        E4["Marketing Campaign"]
    end

    subgraph Routing["Priority Routing"]
        SNS["SNS Topic"]
        CQ["Critical Queue<br/>(SQS FIFO)"]
        TQ["Transactional Queue<br/>(SQS Standard)"]
        MQ["Marketing Queue<br/>(SQS Standard)"]
    end

    subgraph Processing["Notification Processing"]
        DEDUP["Dedup<br/>(idempotency_key)"]
        PREF["Preference<br/>Check"]
        TMPL["Template<br/>Render"]
        LOG["Delivery<br/>Log"]
    end

    subgraph Delivery["Channel Delivery"]
        PUSH["Push<br/>(APNs/FCM)"]
        EMAIL["Email<br/>(SES)"]
        SMS["SMS<br/>(Twilio)"]
    end

    E1 --> SNS
    E2 --> CQ
    E3 --> CQ
    E4 --> MQ
    SNS --> TQ
    SNS --> CQ

    CQ --> DEDUP
    TQ --> DEDUP
    MQ --> DEDUP

    DEDUP --> PREF
    PREF --> TMPL
    TMPL --> LOG
    TMPL --> PUSH
    TMPL --> EMAIL
    TMPL --> SMS
```
