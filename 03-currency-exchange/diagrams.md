# Currency Exchange — Diagrams

## 1. System Context Diagram (C4)

```mermaid
C4Context
    title Currency Exchange — System Context

    Person(user, "NeoBank User", "Exchanges currencies via the app")

    System(fx, "FX Rate Service", "Provides exchange rates, rate locks, and executes currency exchanges")

    System_Ext(provider1, "Rate Provider 1 (e.g., Bloomberg)", "Real-time FX rate feed")
    System_Ext(provider2, "Rate Provider 2 (e.g., Reuters)", "Real-time FX rate feed")
    System_Ext(provider3, "ECB / Central Bank", "Reference rates (daily)")
    System_Ext(wallet, "Wallet Service", "Executes actual balance debit/credit")
    System_Ext(notification, "Notification Service", "Sends exchange confirmation")

    Rel(user, fx, "Request quote, confirm exchange", "HTTPS/REST")
    Rel(fx, provider1, "Poll rates every 5s", "REST/HTTPS")
    Rel(fx, provider2, "Poll rates every 5s", "REST/HTTPS")
    Rel(fx, provider3, "Poll rates daily", "REST/HTTPS")
    Rel(fx, wallet, "Execute debit/credit", "REST internal")
    Rel(fx, notification, "Exchange confirmed event", "SQS async")
```

## 2. Component Diagram

```mermaid
graph TB
    subgraph ClientLayer["Client Layer"]
        App["Mobile App"]
    end

    subgraph GatewayLayer["Gateway"]
        GW["API Gateway"]
    end

    subgraph FXPlatform["FX Rate Platform"]
        FXS["FX Service<br/>(quote, lock, exchange)"]
        RP["Rate Poller<br/>(background, every 5s)"]
        AGG["Rate Aggregator<br/>(median of providers)"]
        SPREAD["Spread Calculator<br/>(in-process library)"]
    end

    subgraph DataLayer["Data Layer"]
        RC[("Redis Rate Cache<br/>rate:FROM:TO → value, TTL=60s")]
        FXDB[("PostgreSQL<br/>rate_locks, rates_history, spread_configs")]
    end

    subgraph Providers["Rate Providers"]
        P1["Provider 1"]
        P2["Provider 2"]
        P3["Provider 3 (ECB)"]
    end

    subgraph Downstream["Downstream"]
        WS["Wallet Service"]
        NS["Notification Service"]
        SQS["SQS"]
    end

    App --> GW
    GW --> FXS
    FXS --> RC
    FXS --> FXDB
    FXS --> SPREAD
    FXS --> WS
    FXS --> SQS
    SQS --> NS

    RP --> P1
    RP --> P2
    RP --> P3
    RP --> AGG
    AGG --> RC
    AGG --> FXDB
```

## 3. Sequence Diagram — Happy Path (Quote + Exchange)

```mermaid
sequenceDiagram
    participant App as Mobile App
    participant GW as API Gateway
    participant FXS as FX Service
    participant Redis as Redis Cache
    participant DB as PostgreSQL
    participant WS as Wallet Service
    participant SQS as SQS

    Note over App: User wants to exchange £100 to USD

    App->>GW: GET /v1/fx/quote?from=GBP&to=USD&amount=10000
    GW->>FXS: Forward request

    FXS->>Redis: GET rate:GBP:USD
    Redis-->>FXS: "1.28410000" (set 3s ago by Rate Poller)

    FXS->>DB: SELECT spread_bps FROM spread_configs WHERE pair=GBP/USD AND plan=STANDARD
    DB-->>FXS: spread_bps=66

    FXS->>FXS: Calculate user_rate = 1.28410000 × (1 - 66/10000) = 1.27561...
    FXS->>FXS: Calculate to_amount = 10000 × 1.27561... = 12756 (USD minor units)

    FXS->>DB: INSERT INTO rate_locks (user_id, GBP, USD, 10000, 12756, ..., expires_at=now+30s)
    DB-->>FXS: rate_lock_id = lock_01HXYZ

    FXS-->>GW: {user_rate: 1.2756, to_amount: 12756, rate_lock_id: lock_01HXYZ, expires_in: 30s}
    GW-->>App: Quote response

    Note over App: User sees rate, taps "Exchange"

    App->>GW: POST /v1/fx/exchange {rate_lock_id: lock_01HXYZ}
    GW->>FXS: Forward request

    FXS->>DB: SELECT * FROM rate_locks WHERE id=lock_01HXYZ AND status='LOCKED' AND expires_at > NOW()
    DB-->>FXS: Lock found, valid

    FXS->>DB: UPDATE rate_locks SET status='USED', used_at=NOW() WHERE id=lock_01HXYZ AND status='LOCKED'
    Note over FXS,DB: If 0 rows updated → lock already used or expired → 409

    FXS->>WS: POST /internal/wallets/fx-transfer<br/>{from:GBP, amount:10000, to:USD, amount:12756}
    WS->>WS: Atomic debit GBP + credit USD in DB transaction
    WS-->>FXS: 200 OK

    FXS->>SQS: Publish EXCHANGE_COMPLETED event (async)
    FXS-->>GW: 201 {exchange_id, status: COMPLETED}
    GW-->>App: Exchange confirmed ✓
```

## 4. Sequence Diagram — Failure Case (Rate Lock Expired + Provider Down)

```mermaid
sequenceDiagram
    participant App as Mobile App
    participant FXS as FX Service
    participant Redis as Redis Cache
    participant RP as Rate Poller
    participant P1 as Provider 1
    participant P2 as Provider 2
    participant DB as PostgreSQL

    Note over App,FXS: Scenario 1: Rate lock expires before confirmation

    App->>FXS: GET /v1/fx/quote (lock_01HXYZ issued with 30s expiry)
    FXS-->>App: Quote with rate_lock_id, expires_at T+30s

    Note over App: User hesitates, 35 seconds pass

    App->>FXS: POST /v1/fx/exchange {rate_lock_id: lock_01HXYZ}
    FXS->>DB: SELECT * FROM rate_locks WHERE id=lock_01HXYZ AND expires_at > NOW()
    DB-->>FXS: No rows (lock expired)
    FXS-->>App: 410 RATE_LOCK_EXPIRED<br/>{"error": "Rate expired, request new quote"}

    Note over App,FXS: Scenario 2: One provider is down

    RP->>P1: GET /rates?pairs=GBPUSD
    P1--xRP: Timeout (provider down)

    RP->>P2: GET /rates?pairs=GBPUSD
    P2-->>RP: "1.28430000"

    Note over RP: Only 1 of 3 providers available
    RP->>RP: Use single provider rate (no median possible)
    RP->>RP: Increase spread by 50bps (higher uncertainty)
    RP->>Redis: SET rate:GBP:USD "1.28430000" EX 60
    RP->>RP: Alert: "Provider 1 down, using single-source rate"

    Note over RP,P1: Provider 3 (ECB) checked as tiebreaker
    RP->>P1: Retry after 30s
```

## 5. Data Flow Diagram — Rate Lifecycle

```mermaid
flowchart TD
    subgraph Ingestion["Rate Ingestion (every 5s)"]
        P1["Provider 1 API"]
        P2["Provider 2 API"]
        P3["ECB Reference"]
        POLL["Rate Poller"]
        VALID["Anomaly Validator<br/>(>10% change = reject)"]
        AGG["Aggregator<br/>(median of valid rates)"]
    end

    subgraph Serving["Rate Serving"]
        CACHE["Redis Cache<br/>rate:FROM:TO<br/>TTL=60s"]
        FXS["FX Service"]
        SPREAD["Spread Calculator"]
        LOCK["Rate Lock<br/>rate_locks table"]
    end

    subgraph Execution["Exchange Execution"]
        EXEC["Execute Transfer<br/>(Wallet Service)"]
    end

    subgraph History["Historical Storage"]
        HIST[("rates_history<br/>PostgreSQL")]
        ANL["Analytics<br/>OHLC reports"]
    end

    P1 --> POLL
    P2 --> POLL
    P3 --> POLL

    POLL --> VALID
    VALID -->|valid| AGG
    VALID -->|anomaly| POLL

    AGG --> CACHE
    AGG --> HIST

    CACHE --> FXS
    FXS --> SPREAD
    SPREAD --> LOCK
    LOCK --> EXEC

    HIST --> ANL
```

## 6. Sequence Diagram — Rate Poller Anomaly Detection

```mermaid
sequenceDiagram
    participant RP as Rate Poller
    participant P1 as Provider 1
    participant P2 as Provider 2
    participant P3 as Provider 3
    participant VALID as Validator
    participant Redis as Redis Cache
    participant Alert as Monitoring

    RP->>P1: GET /rates (GBP/USD)
    RP->>P2: GET /rates (GBP/USD)
    RP->>P3: GET /rates (GBP/USD)

    P1-->>RP: 1.28410000
    P2-->>RP: 0.72341000  ← anomaly! (inverted rate bug)
    P3-->>RP: 1.28390000

    RP->>VALID: Validate [1.28410000, 0.72341000, 1.28390000]
    VALID->>VALID: Previous rate: 1.28350000
    VALID->>VALID: P2 rate deviates 43.6% from previous → reject P2
    VALID-->>RP: valid_rates = [1.28410000, 1.28390000]

    RP->>Alert: Emit metric: provider_anomaly{provider=2, pair=GBPUSD}
    Note over RP,Alert: If 3 anomalies in 60s → PagerDuty alert

    RP->>RP: aggregate = median([1.28410000, 1.28390000]) = 1.28400000
    RP->>Redis: SET rate:GBP:USD "1.28400000" EX 60
```
