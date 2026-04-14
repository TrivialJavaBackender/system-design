# Real-time Fraud Detection

## What This Is

A system that evaluates every payment transaction in real time and decides: approve or decline. The decision must be made within the authorization window (<100ms contribution to a <300ms total authorization budget), must be explainable for false-positive disputes, and must improve over time as fraud patterns evolve.

## The Core Problems to Solve

### 1. Latency — the hard constraint
Fraud scoring happens synchronously in the authorization path. The card network gives us ~2 seconds; our internal SLA is <300ms total. Fraud scoring must contribute no more than 50–100ms of that budget. This rules out complex ML models with heavy inference times in the hot path.

### 2. Accuracy — false positives are costly
Blocking a legitimate transaction frustrates customers. A user whose card is declined in front of a merchant is a support ticket, a complaint, and potentially a churn event. The false positive rate must be low, and there must be a fast path to dispute and reinstate.

### 3. Feature freshness — stale features miss fraud
Fraud signals are often time-sensitive: "3 transactions in the last 10 minutes from different countries." Features computed hours ago miss these patterns. Real-time feature computation is required.

### 4. Adaptability — fraud patterns change daily
Static rules catch yesterday's fraud. New patterns emerge constantly. The system must support fast rule updates without redeployment, and must learn from feedback (declined → confirmed fraud vs. declined → false positive).

### 5. Explainability — why was this declined?
For regulatory compliance and customer service, every decline must be explainable. Black-box ML models fail this requirement in isolation. A rule engine always wins on explainability.

## Key Numbers (memorize these)

| Metric | Value |
|--------|-------|
| Fraud scoring latency budget | < 100ms P99 |
| Card authorization total budget | < 300ms P99 |
| Fraud rate (industry average) | 0.1–0.3% of transactions |
| False positive target | < 0.5% of legitimate transactions |
| Peak transactions to score | ~10,000 RPS |
| Rule evaluation time | < 10ms per transaction |
| ML model inference time (simple) | 10–50ms |
| Chargeback window | 120 days |

## Sub-processes to Decompose

1. **Real-time scoring** — synchronous decision at authorization time (<100ms)
2. **Feature computation** — real-time features (velocity, location, device) + historical features
3. **Rule management** — CRUD for rules, rule versioning, enable/disable without deploy
4. **Case management** — manual review queue for borderline cases
5. **Feedback loop** — confirmed fraud / false positive labels feed back into rule and model updates
6. **Reporting** — fraud rate metrics, rule effectiveness, blocked amount by category

## The Simplest Architecture That Works

**Start with a rule engine.** Rules like "block if transaction velocity > 5 in 1 hour" or "block if country differs from device country" are fast (<10ms), explainable, and cover the majority of fraud patterns. A rule engine can be updated without ML expertise or model retraining.

**Add ML as a second layer** only when rule complexity grows unmanageable (100+ rules with complex interactions). The ML model scores based on features from a feature store; the rule engine applies the score threshold as one of its rules.

**Don't start with ML.** An ML model requires a feature pipeline, training infrastructure, model registry, A/B testing framework, and drift monitoring. A rule engine requires a database table and a loop. At interview time, start with the rule engine and mention ML as a natural evolution.
