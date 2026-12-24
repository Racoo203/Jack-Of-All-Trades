---
title: "Cloud Monitoring"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Monitoring and optimization"
unit: "Cloud Fundamentals"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud Computing module page (Azure Monitor); Microsoft Learn, Azure Monitor Metrics"
tags: [cloud-computing, cloud-fundamentals, monitoring]
---
## Definition
**Monitoring** collects signals from a running system to know whether it works, to receive a warning when it does not, and to find the cause. In Azure this is **Azure Monitor**.

| Signal | What it is | Answers |
|---|---|---|
| Metric | a number at regular intervals: CPU, requests per minute | *is* something wrong? |
| Log | a text or structured record of an event | *what* happened? |
| Trace | the path of one request through the services, with times | *where* was the time spent? |

The monitoring of a *model* (are its inputs and predictions still valid?) is another layer: [[Data Drift and Model Monitoring]].

## Properties
### The pieces in Azure
- **Metrics**: collected without configuration, normally every minute, and kept 93 days.
- **Logs** (Log Analytics): must be sent there, are charged by volume, and are queried with the language KQL.
- **Application Insights**: requests, errors and dependencies of an application.
- **Alerts**: a condition plus an action, such as an email or a function.

### Four signals for any service
<!-- ADDED: canonical, not in source notes -->
Latency, traffic, errors and saturation (how full the scarcest resource is). Latency is reported with percentiles and not with the mean ([[Model Serving API]]).

### Good alerts
- They measure what the user suffers (errors, slowness) before internal causes (CPU).
- They ask for a duration: "above 5% for 10 minutes".
- Each one has something to do. If nobody acts on it, it is removed.

### The arithmetic of false alarms
<!-- ADDED: canonical, not in source notes -->
A check that runs every minute with a false alarm probability $p$ gives $1440\,p$ false alarms a day on average. With $p=0.1\%$ that is 1.4 a day for each metric. If the noise were independent between minutes, asking for 3 bad minutes in a row would lower the probability of any given triple to $p^3=10^{-9}$. Real noise is correlated, so the gain is smaller, but the direction is the same. The price is detecting two minutes later.

### Service objectives
<!-- ADDED: canonical, not in source notes -->
An **SLA** is the provider's contract, with compensation if it fails. An **SLO** is the team's own goal. An SLO of 99.9% leaves an **error budget** of $0.1\%\cdot43{,}800\approx44$ minutes in a 730-hour month. If it is spent, reliability goes before new features.

## Examples
Failed requests by hour in the last day, in KQL. It has not been run:

```sql
requests
| where timestamp > ago(1d)
| summarize total = count(), failed = countif(success == false)
    by bin(timestamp, 1h)
| extend rate = round(100.0 * failed / total, 2)
| order by timestamp asc
```

It reads from top to bottom, each line on the result of the one before. This is the order in which a `SELECT` is evaluated and not the order in which it is written ([[SELECT Statement]]).

## See also
[[Cloud Computing]], [[Cloud Scalability]], [[Cloud Cost Management]], [[Data Drift and Model Monitoring]], [[Model Serving API]], [[LLM Observability]]
