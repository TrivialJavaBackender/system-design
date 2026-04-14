# Limits & Risk Control — Diagrams

## 1. System Context Diagram (C4)

```mermaid
C4Context
    title Limits & Risk Control — System Context

    Person(user, "NeoBank User", "Manages card limits via the app")
    Person(admin, "Risk Admin", "Configures platform-wide limits")

    System(limits, "Limits & Risk Service", "Enforces spend and velocity limits in real time")

    System_Ext(payment, "Payment Service", "Calls limit check before every authorization")
    System_Ext(fraud, "Fraud Service", "Uses limit data as fraud signals")
    System_Ext(notification, "Notification Service", "Notifies users when limits are hit")

    Rel(payment, limits, "Check limits before auth (sync)", "REST <20ms")
    Rel(limits, payment, "APPROVED / DECLINED + remaining", "REST")
    Rel(user, limits, "View/update card limits", "HTTPS/REST")
    Rel(admin, limits, "Configure platform limits", "HTTPS/REST")
    Rel(limits, notification, "Limit reached event", "SQS async")
```

## 2. Component Diagram

```mermaid
graph TB
    subgraph Callers["Callers"]
        PS["Payment Service"]
        UA["User App<br/>(card limit UI)"]
        ADMIN["Admin Portal<br/>(platform limits)"]
    end

    subgraph LimitsService["Limits Service"]
        API["Limits API"]
        HR["Hierarchy Resolver<br/>(global → user → card)"]
        SW["Sliding Window<br/>Checker"]
        FW["Fixed Window<br/>Checker"]
        LUA["Lua Script<br/>(atomic check+incr)"]
    end

    subgraph DataLayer["Data Layer"]
        RC[("Redis Cluster<br/>Velocity counters (ZSET)<br/>Daily counters (STRING)<br/>Config cache")]
        PG[("PostgreSQL<br/>limit_configs (source of truth)<br/>limit_events (audit log)")]
    end

    subgraph Downstream["Downstream"]
        SQS["SQS"]
        NS["Notification Service"]
    end

    PS --> API
    UA --> API
    ADMIN --> API

    API --> HR
    HR --> SW
    HR --> FW
    SW --> LUA
    FW --> LUA
    LUA --> RC
    HR --> RC
    API --> PG
    API --> SQS
    SQS --> NS
```

## 3. Sequence Diagram — Happy Path (All Limits Pass)

```mermaid
sequenceDiagram
    participant PS as Payment Service
    participant LS as Limits Service
    participant Redis as Redis Cluster
    participant PG as PostgreSQL

    PS->>LS: POST /internal/limits/check<br/>{user_id, card_id, amount=2500, currency=GBP}

    Note over LS: Load applicable limits (hierarchy)
    LS->>Redis: MGET limit_config:global:DAILY_SPEND<br/>limit_config:usr_123:DAILY_SPEND<br/>limit_config:card_456:DAILY_SPEND
    Redis-->>LS: [100000, 50000, 20000]  ← all from cache

    Note over LS: Run atomic checks — left to right in hierarchy

    LS->>Redis: Lua script (GLOBAL daily spend)<br/>key=limit:daily:spend:GLOBAL:2024-01-15<br/>limit=100000, amount=2500
    Redis-->>LS: {approved:1, new_total:47500}

    LS->>Redis: Lua script (USER daily spend)<br/>key=limit:daily:spend:usr_123:2024-01-15<br/>limit=50000, amount=2500
    Redis-->>LS: {approved:1, new_total:22500}

    LS->>Redis: Lua script (CARD daily spend)<br/>key=limit:daily:spend:card_456:2024-01-15<br/>limit=20000, amount=2500
    Redis-->>LS: {approved:1, new_total:12500}

    LS->>Redis: Lua script (USER velocity)<br/>key=limit:velocity:usr_123:1h<br/>max_count=10, new tx
    Redis-->>LS: {approved:1, count:4}

    Note over LS: All checks passed
    LS->>PG: INSERT limit_events (async, non-blocking)

    LS-->>PS: {approved:true, checks:[{DAILY_SPEND, used:22500, limit:50000, remaining:27500},...]}

    Note over LS,PS: Total elapsed: ~8ms
```

## 4. Sequence Diagram — Failure Case (Daily Limit Exceeded)

```mermaid
sequenceDiagram
    participant PS as Payment Service
    participant LS as Limits Service
    participant Redis as Redis Cluster
    participant PG as PostgreSQL
    participant SQS as SQS
    participant NS as Notification Service

    PS->>LS: POST /internal/limits/check<br/>{user_id, amount=5500, daily_used=95000}

    LS->>Redis: MGET configs → [100000, 100000, 20000]

    LS->>Redis: Lua script (GLOBAL): current=95000, +5500=100500 > 100000
    Redis-->>LS: {approved:0, current:95000, limit:100000}

    Note over LS: Global limit exceeded — stop here, don't increment user/card counters

    LS->>PG: INSERT limit_events (check_result=DECLINED, ...)

    LS->>SQS: Publish LIMIT_REACHED event (async)
    SQS->>NS: Notify user "Daily spending limit reached. Resets at midnight."

    LS-->>PS: {approved:false, violated_limit:{type:DAILY_SPEND, scope:GLOBAL, used:95000, limit:100000, remaining:0, resets_at: midnight}}

    PS-->>PS: Decline payment with reason LIMIT_EXCEEDED
```

## 5. Sequence Diagram — Limit Change Mid-Day

```mermaid
sequenceDiagram
    participant Admin as Risk Admin
    participant API as Limits API
    participant PG as PostgreSQL
    participant Redis as Redis

    Note over Admin: User has used £800 of £1,000 daily limit (2 PM)

    Admin->>API: PUT /internal/limits/user/usr_123<br/>{ limit_type: DAILY_SPEND, amount: 200000 }

    API->>PG: UPDATE limit_configs SET amount=200000<br/>WHERE scope_id=usr_123 AND limit_type=DAILY_SPEND
    PG-->>API: 1 row updated

    API->>Redis: DEL limit_config:usr_123:DAILY_SPEND
    Redis-->>API: 1 (key deleted from cache)

    API-->>Admin: {effective_immediately: true}

    Note over Redis: Cache is now empty for this key

    Note over API: Next payment request for this user...

    API->>Redis: GET limit_config:usr_123:DAILY_SPEND
    Redis-->>API: nil (cache miss)

    API->>PG: SELECT * FROM limit_configs WHERE scope_id=usr_123
    PG-->>API: {amount: 200000}  ← new limit

    API->>Redis: SET limit_config:usr_123:DAILY_SPEND "200000" EX 60

    Note over API: Lua script now uses limit=200000
    Note over API: current_usage=80000 (£800 used)
    Note over API: remaining=200000-80000=120000 (£1,200 remaining) ✓
```

## 6. Data Flow Diagram — Limit Check Pipeline

```mermaid
flowchart LR
    subgraph Input["Request"]
        REQ["Limit Check Request<br/>{user_id, card_id, amount, type}"]
    end

    subgraph ConfigLoad["Config Load (Redis cache)"]
        CL1["Load GLOBAL config"]
        CL2["Load USER config"]
        CL3["Load CARD config"]
        DB["PostgreSQL<br/>(cache miss fallback)"]
    end

    subgraph CheckLayer["Atomic Checks (Redis Lua)"]
        G["GLOBAL limits<br/>(platform max)"]
        U["USER limits<br/>(user's daily/weekly)"]
        C["CARD limits<br/>(per-card limit)"]
        V["VELOCITY checks<br/>(N tx per hour)"]
    end

    subgraph Decision["Decision"]
        DEC{All pass?}
        APPROVE["APPROVED<br/>+ remaining info"]
        DECLINE["DECLINED<br/>+ violated limit"]
    end

    subgraph Async["Async (non-blocking)"]
        LOG["limit_events<br/>audit log"]
        NOTIF["SQS → Notification<br/>(if limit reached)"]
    end

    REQ --> CL1 & CL2 & CL3
    CL1 & CL2 & CL3 -.miss.-> DB
    CL1 --> G
    CL2 --> U
    CL3 --> C
    REQ --> V

    G & U & C & V --> DEC
    DEC -->|yes| APPROVE
    DEC -->|no| DECLINE

    APPROVE & DECLINE --> LOG
    DECLINE --> NOTIF
```
