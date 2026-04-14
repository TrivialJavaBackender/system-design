# NeoBank System Design Interview Prep

A complete, senior-engineer-level preparation kit for NeoBank system design interviews, built around **direct feedback from NeoBank HR** on why candidates fail.

---

## Why Candidates Fail (memorize these)

| Rank | Failure Mode | Fix |
|------|-------------|-----|
| #1 | **Overengineering** — Kafka when SQS suffices, CQRS when CRUD works, 10 microservices when 3 do the job | Always ask: "Is there a simpler option that meets the requirements?" |
| #2 | **No logical flow** — jumping between ideas, decisions without justification | Every choice needs an explicit "because..." |
| #3 | **Poor time management** — 30 min on HLD, no LLD, no resilience section | Timebox each phase strictly |
| #4 | **Waiting for guidance** — the interviewer should not be leading YOU | You must drive the conversation from first sentence to last |

---

## Repository Structure

```
00-interview-strategy/     ← Start here. Master the interview format first.
  structure.md

01-payment-processing/     ← Highest priority. Core NeoBank domain.
02-fraud-detection/        ← Second priority. Real-time constraint is the key challenge.
03-currency-exchange/      ← Third. FX precision and rate caching are the gotchas.
04-notification-system/    ← Fourth. Fan-out and priority separation.
05-wallet-balance/         ← Fifth. Ledger design and double-spend prevention.
06-limits-risk-control/    ← Sixth. Redis rate limiting patterns.
```

Each topic folder contains:
- `README.md` — overview and the core problems to solve
- `architecture.md` — functional reqs, HLD, LLD, APIs, schemas, security
- `approaches.md` — 2–4 alternatives per major decision with NeoBank recommendations
- `diagrams.md` — valid Mermaid diagrams (C4, component, sequence happy + failure, data flow)
- `tradeoffs.md` — decision tables, CAP positioning, overengineering callouts
- `interview-tips.md` — 5 questions to ask, user stories, weak vs strong answers, gotchas

---

## 1-Week Study Plan

### Day 1 — Interview Format + Payment Processing
**Morning (2h):** Read `00-interview-strategy/structure.md` completely. Practice the 4-phase structure out loud using a timer.
**Afternoon (3h):** Study `01-payment-processing/` — all 6 files. Focus on: auth→clearing→settlement flow, idempotency key design, Saga orchestration vs choreography.
**Evening (1h):** Do a mock verbal walkthrough of payment processing. Record yourself. Check: Did you lead? Did you justify every decision? Did you finish end-to-end?

### Day 2 — Fraud Detection + Currency Exchange
**Morning (2.5h):** Study `02-fraud-detection/` — all 6 files. Key insight: rule engine is simpler and preferred over ML for initial design. <100ms constraint drives all decisions.
**Afternoon (2.5h):** Study `03-currency-exchange/` — all 6 files. Key insight: polling > streaming for rate ingestion, NUMERIC(19,4) for money, rate lock at transaction start.
**Evening (1h):** Mock verbal: "Design a currency exchange system." Time yourself through all 4 phases.

### Day 3 — Notification System + Wallet/Balance
**Morning (2.5h):** Study `04-notification-system/` — all 6 files. Key: SQS/SNS over Kafka, separate queues per priority, deduplication by idempotency key.
**Afternoon (2.5h):** Study `05-wallet-balance/` — all 6 files. Key: double-entry ledger, snapshot+delta balance, SELECT FOR UPDATE for debit contention.
**Evening (1h):** Mock verbal: "Design a wallet balance system." Focus on leading the requirements phase.

### Day 4 — Limits & Risk Control + Full Review
**Morning (2h):** Study `06-limits-risk-control/` — all 6 files. Key: Redis sliding window is simplest, global→user→card hierarchy, atomic check-and-decrement.
**Afternoon (3h):** Re-read all `tradeoffs.md` files. For each, answer: why is the "simpler option" simpler? What would trigger the upgrade?
**Evening (1h):** Re-read all `interview-tips.md` files. Memorize the key numbers table for each topic.

### Day 5 — Mock Interview Day
**Session 1 (1h):** Full mock: "Design a payment processing system." Strict timer: 12 min requirements, 18 min HLD, 15 min LLD, 10 min resilience, 5 min Q&A.
**Session 2 (1h):** Full mock: "Design a fraud detection system."
**Gap analysis (1h):** What did you skip? What did you justify poorly? Which diagrams could you not draw from memory?

### Day 6 — Weak Areas + Fintech Depth
**Focus (4h):** For the 2 topics you felt weakest on: re-read architecture.md and approaches.md. Draw the diagrams from memory. Write out the API endpoints from memory.
**Fintech patterns (2h):** Study these cross-cutting patterns deeply: Outbox pattern, Saga (orchestration vs choreography), double-entry bookkeeping, idempotency key patterns, reconciliation.

### Day 7 — Final Prep
**Morning (2h):** Read all `interview-tips.md` files one more time. Memorize the 5 clarifying questions per topic.
**Afternoon (2h):** Do one final full mock. This time, ask the interviewer's 3 most-likely questions to yourself and answer them before they ask.
**Evening:** Rest. Review the failure modes table at the top of this README one more time.

---

## The Simplicity Test (apply to every decision)

Before proposing ANY technology or pattern, ask yourself:

1. **Kafka?** → Do I need replay, log compaction, or >10K msg/s sustained throughput? If no → SQS/SNS.
2. **Cassandra?** → Do I need >50K writes/s or global multi-region writes? If no → PostgreSQL.
3. **CQRS?** → Do I have genuinely divergent read/write models? If no → CRUD with read replicas.
4. **Event Sourcing?** → Is full audit trail or temporal replay a core product requirement? If no → CRUD + audit log table.
5. **gRPC?** → Are these internal services with latency-critical communication? If no → REST.
6. **Microservices N+1?** → Can this responsibility live in an existing service without coupling? If yes → don't split.

---

## Key Fintech Patterns (quick reference)

| Pattern | When to use | When it's overkill |
|---------|------------|-------------------|
| **Idempotency key** | All financial writes | Never overkill — always use |
| **Outbox pattern** | Need guaranteed event publish after DB write | Simple cases — use DB transaction + async retry instead |
| **Saga (orchestration)** | Multi-service transaction with compensation | Single-service or 2-service flows |
| **SELECT FOR UPDATE** | Concurrent debit on same account | High-contention scenarios → consider queue |
| **Snapshot + delta balance** | Large number of ledger entries | Always prefer over full-scan |
| **Redis sliding window** | Rate limiting / velocity checks | Distributed global limits → add Lua script |
| **Reconciliation job** | Detect inconsistencies between systems | Real-time — don't reconcile in hot path |

---

## Regulatory Quick Reference

| Regulation | Scope | What it means for design |
|-----------|-------|--------------------------|
| **PCI-DSS** | Card data (PAN, CVV) | Encrypt at rest + transit, tokenize PANs, audit logs, network segmentation |
| **GDPR** | EU personal data | Right to erasure (soft delete), data minimization, consent tracking |
| **PSD2** | EU payment services | Strong Customer Authentication (SCA), open banking APIs, fraud reporting |
| **AML/KYC** | Anti-money laundering | Transaction monitoring, suspicious activity reporting, customer due diligence |
