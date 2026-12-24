---
title: "Real-time vs Batch Deployment"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps), Module 1"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Original text; topic outline from the Microsoft Learn MLOps path"
tags: [mlops, azure-ml]
---
## Definition
Deploying a model means exposing it behind an **endpoint**, an address other software can call.

- **Real-time (online)**: the caller sends one or a few inputs and waits for the answer.
- **Batch**: a job is triggered, scores a whole file or table, and writes the results somewhere to be read later.

## Properties
### The deciding question is when the prediction is consumed
How often data *arrives* does not settle it. A sensor may report every second while its forecast is read once a day, which is a batch problem. The useful question is: *what is the longest acceptable delay between the input existing and the prediction being used?*

- Shorter than a job start-up (seconds or less): real-time.
- Hours or more: batch.
- In between: small frequent batches, or a queue in front of an online endpoint.

If all possible inputs are known in advance, there is a third option: score them in batch and serve the stored answers from a database. The user sees an instant response and no model runs online.

### Cost
Let an online deployment keep $m$ nodes running at $c$ per node-hour, and let a batch job need $h$ node-hours per run, $r$ runs per month. Over a 730-hour month,

$$
\text{online}=730\,m\,c,\qquad \text{batch}=r\,h\,c .
$$

Online cost is driven by being *available*; batch cost by the *work* done. Batch is cheaper whenever $r\,h<730\,m$, which is nearly always true for infrequent scoring.

### Engineering differences
| | Real-time | Batch |
|---|---|---|
| Optimised for | latency of one request | throughput of the whole set |
| Compute | containers, always on | cluster that scales to zero |
| Failure | a user sees an error | the job is retried |
| Features | must be computed or looked up in milliseconds | can be heavy joins |
| Main risk | training-serving skew | stale predictions |

**Training-serving skew** means a feature is computed one way in the training query and another way in the online code. Sharing the same feature function between both is the usual cure.

## Examples
**Churn calls.** The front desk works through a list each Monday, so batch. One 0.5 node-hour run per week is about $4.3\times0.5\approx2.2$ node-hours a month, against 730 for a single always-on node.

**Class recommendation in the app.** The suggestion depends on what the member just tapped, so real-time.

**Same model, both modes.** The churn score is computed weekly in batch and stored; the app reads the stored value when a member opens their profile.

## See also
[[Azure Machine Learning Workspace and Compute]], [[MLflow Tracking]], [[Azure ML Command Jobs]], [[Model Serving API]], [[Model Dashboards]], [[Model Deployment Strategies]], [[Docker Containers]]
