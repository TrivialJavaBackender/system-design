# Fraud Detection — Diagrams

## 1. System Context Diagram (C4)

```mermaid
C4Context
    title Fraud Detection — System Context

    Person(user, "NeoBank User", "Makes payments that are scored for fraud")
    Person(analyst, "Fraud Analyst", "Reviews flagged transactions, updates rules")

    System(fraud, "Fraud Detection Platform", "Scores transactions in real-time, manages rules and cases")

    System_Ext(payment, "Payment System", "Calls fraud scoring before authorizing every transaction")
    System_Ext(notification, "Notification System", "Notifies users of declined transactions")
    System_Ext(card_network, "Visa/Mastercard", "Provides transaction metadata for scoring")

    Rel(payment, fraud, "Score transaction (sync)", "REST <100ms")
    Rel(fraud, payment, "APPROVE/DECLINE/REVIEW", "REST")
    Rel(fraud, notification, "Decline notification event", "SQS async")
    Rel(analyst, fraud, "Review cases, manage rules", "HTTPS/REST")
    Rel(user, payment, "Makes payment", "HTTPS")
```

## 2. Component Diagram

```mermaid
graph TB
    subgraph PaymentFlow["Payment Flow (sync, <100ms)"]
        PS["Payment Service"]
    end

    subgraph FraudPlatform["Fraud Detection Platform"]
        FSS["Fraud Scoring Service<br/>Orchestrator"]
        RE["Rule Engine<br/>(in-process)"]
        RCache["Rules Cache<br/>(Redis, refreshed 30s)"]
        FStore["Feature Store<br/>(Redis ZSET/SET/STRING)"]
        FDB[("Fraud Assessments DB<br/>PostgreSQL")]
    end

    subgraph AsyncProcessing["Async Processing"]
        SQS["SQS Queue<br/>(fraud events)"]
        CM["Case Management<br/>Service"]
        FB["Feedback Processor"]
        ANL["Analytics Service"]
        ML["ML Scorer<br/>(post-auth, optional)"]
    end

    subgraph Admin["Admin Plane"]
        RDB[("Rules DB<br/>PostgreSQL")]
        AdminAPI["Admin API<br/>(rule management)"]
    end

    PS -->|sync| FSS
    FSS --> RE
    FSS --> FStore
    RE --> RCache
    RCache -.loads.-> RDB
    FSS --> FDB
    FSS --> SQS

    SQS --> CM
    SQS --> FB
    SQS --> ANL
    SQS --> ML

    FB -.updates rules.-> RDB
    AdminAPI --> RDB
    CM --> SQS
```

## 3. Sequence Diagram — Happy Path (Transaction Approved)

```mermaid
sequenceDiagram
    participant PS as Payment Service
    participant FSS as Fraud Scoring Service
    participant FStore as Feature Store (Redis)
    participant RE as Rule Engine
    participant FDB as Fraud DB
    participant SQS as SQS

    PS->>FSS: POST /internal/v1/fraud/score<br/>{payment_id, user_id, amount, merchant, device}

    Note over FSS: Target: return in <100ms

    par Fetch features in parallel (Redis pipeline, ~5ms)
        FSS->>FStore: ZCARD tx_count:{user_id}:1h
        FSS->>FStore: SMEMBERS countries_24h:{user_id}
        FSS->>FStore: GET last_device:{user_id}
        FSS->>FStore: EXISTS merchant_seen:{user_id}:{merchant_id}
    end
    FStore-->>FSS: {tx_count:2, countries:[GB], device:dev_abc, merchant_seen:true}

    FSS->>RE: evaluate(features, rules_cache)
    RE->>RE: Rule 1: tx_count_1h=2 <= 5 → no match
    RE->>RE: Rule 2: transaction_country=GB, last_country=GB → no match
    RE->>RE: Rule 3: merchant previously seen → APPROVE signal
    RE-->>FSS: {fraud_score: 5, fired_rules: [], decision: APPROVE}

    FSS->>FStore: Update features (async, non-blocking)
    Note over FSS,FStore: ZADD tx_count:{user_id}:1h<br/>SADD countries_24h:{user_id} GB<br/>SET merchant_seen:{user_id}:{merchant_id}

    FSS-->>PS: {decision: APPROVE, fraud_score: 5, latency_ms: 42}

    Note over FSS,FDB: Async — persist assessment
    FSS->>FDB: INSERT fraud_assessments (async via outbox)
    FSS->>SQS: Publish TRANSACTION_SCORED event (async)
```

## 4. Sequence Diagram — Failure Case (Fraud Detected, False Positive Flow)

```mermaid
sequenceDiagram
    participant PS as Payment Service
    participant FSS as Fraud Scoring Service
    participant FStore as Feature Store (Redis)
    participant RE as Rule Engine
    participant SQS as SQS
    participant CM as Case Management
    participant Agent as Fraud Analyst
    participant NS as Notification Service

    Note over PS,FSS: Transaction from new country, high velocity
    PS->>FSS: POST /internal/v1/fraud/score<br/>{amount:50000, country:RO, tx_count_1h:8}

    FSS->>FStore: Fetch features (parallel)
    FStore-->>FSS: {tx_count_1h:8, last_country:GB, this_country:RO}

    FSS->>RE: evaluate(features)
    RE->>RE: VELOCITY_5_IN_1H: tx_count=8 > 5 → score += 40
    RE->>RE: NEW_COUNTRY_HIGH_AMOUNT: RO != GB, amount > 20000 → score += 50
    RE-->>FSS: {fraud_score: 90, decision: DECLINE, fired_rules: [VELOCITY_5_IN_1H, NEW_COUNTRY_HIGH_AMOUNT]}

    FSS-->>PS: {decision: DECLINE, fraud_score: 90}
    PS-->>PS: Reject payment

    FSS->>SQS: Publish TRANSACTION_DECLINED event
    SQS->>NS: Notify user "payment declined for security reasons"
    SQS->>CM: Create fraud case for review

    Note over Agent,CM: User calls support — was on holiday in Romania

    Agent->>CM: GET /cases/{case_id}
    CM-->>Agent: {assessment details, fired rules, features}

    Agent->>CM: POST /cases/{case_id}/outcome<br/>{outcome: FALSE_POSITIVE, notes: "user on holiday"}
    CM->>SQS: Publish FALSE_POSITIVE_CONFIRMED event

    SQS->>NS: Notify user "payment restriction lifted"
    Note over SQS: Feedback Processor consumes FALSE_POSITIVE event
    SQS->>SQS: Update rule thresholds for Romania-specific pattern

    Note over Agent: Fraud analyst may adjust rule: "Allow Romania if previous travel history exists"
```

## 5. Sequence Diagram — Fraud Service Unavailable (Fail-Open)

```mermaid
sequenceDiagram
    participant PS as Payment Service
    participant FSS as Fraud Scoring Service
    participant Monitor as Monitoring / Alerting

    PS->>FSS: POST /internal/v1/fraud/score
    Note over FSS: Service times out after 100ms

    FSS--xPS: Timeout (no response)

    PS->>PS: Log: fraud_check_skipped=true, payment_id=X
    PS->>PS: Approve payment (fail-open)
    PS->>Monitor: Increment metric: fraud_check_skip_count

    Note over Monitor: If skip_count > 1% in 60s → PagerDuty alert

    Monitor->>Monitor: Alert: "Fraud service degraded — manual review required"

    Note over PS: Post-authorization: payment flagged for async ML review
    PS->>PS: Set payment.fraud_review_required=true
```

## 6. Data Flow Diagram — Feature Update Pipeline

```mermaid
flowchart LR
    subgraph Sources["Event Sources"]
        TXEvent["Transaction Event<br/>(on payment completion)"]
        CBEvent["Chargeback Event<br/>(from card network, days later)"]
        CaseEvent["Case Resolution<br/>(fraud analyst decision)"]
    end

    subgraph FeatureUpdate["Real-time Feature Update"]
        FU1["Update velocity counter<br/>ZADD + ZREMRANGEBYSCORE"]
        FU2["Update country set<br/>SADD countries_24h"]
        FU3["Update device record<br/>SET last_device"]
        FU4["Update merchant seen<br/>SETEX merchant_seen"]
    end

    subgraph Storage["Storage"]
        Redis["Feature Store<br/>(Redis)"]
        PG["Fraud Assessments DB<br/>(PostgreSQL)"]
    end

    subgraph Learning["Model Learning"]
        Labels["Label Store<br/>(confirmed fraud / FP)"]
        Rules["Rule Threshold Updates<br/>(automatic)"]
        MLTrain["ML Model Retraining<br/>(weekly batch)"]
    end

    TXEvent --> FU1
    TXEvent --> FU2
    TXEvent --> FU3
    TXEvent --> FU4

    FU1 --> Redis
    FU2 --> Redis
    FU3 --> Redis
    FU4 --> Redis

    TXEvent --> PG

    CBEvent --> Labels
    CaseEvent --> Labels

    Labels --> Rules
    Labels --> MLTrain
    Rules --> Redis
```
