---
title: "Model Deployment Strategies"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps)"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [mlops, deployment]
---
## Definition
A **deployment strategy** is the way of replacing the model in use with a new one while limiting the damage if the new one is worse. A good result on the test set is not enough: the real data, the load and the reaction of the users are only seen in production.

| Strategy | What happens | Exposes users | Needs |
|---|---|---|---|
| Direct replacement | the new one takes over at once | all | a plan to go back |
| Blue-green | two complete copies; traffic switches in one step | all, but going back is immediate | double capacity for a while |
| Shadow | the new one receives copies of the requests, and its answers are not used | none | double computation |
| Canary | a small share of the traffic, which grows if all goes well | few at first | metrics by version |
| A/B test | users divided at random to *measure* a difference | a chosen share | a prior sample size |

## Properties
### Shadow measures the service, not the effect
In shadow mode errors, latency and disagreement with the current model can be observed. What cannot be observed is how people would have reacted. If the churn model decides whom to call, only the calls made have a result.

### How long the canary lasts
To detect that a rate goes from $p_1$ to $p_2$ with significance $\alpha$ (two-sided) and power $1-\beta$, each version needs approximately
$$
n=\frac{(z_{1-\alpha/2}+z_{1-\beta})^2\,[p_1(1-p_1)+p_2(1-p_2)]}{(p_2-p_1)^2}
$$
requests ([[Z-Test for Proportions]]). To notice that errors go from 1% to 2% with $\alpha=0.05$ and power 0.8: $n\approx2316$. With 5% of the traffic and 10,000 requests a day, the canary receives 500 a day and needs almost 5 days. An error rate of 20% needs only about 40 requests, less than two hours. Small differences need time, so the length is decided beforehand and not by looking at the results every day.

### Assign by user
The version is chosen with a hash of the user's identifier, `hash(id) % 100 < 5`, and not at random in each request. Then each person always sees the same version, and going from 5% to 20% keeps those who were already in.

### Going back
**Rollback** has to be a change of pointer, and not a new training: the previous version is still in the [[Model Registry]] and its image is still built. It must be tested before it is needed, and the condition that triggers it is written before deploying. Two things make it difficult:
- changes to the data format that the old version cannot read;
- data already produced by the bad version.

### Allocating traffic while learning
An A/B test keeps the split fixed until the end. [[Multi-armed bandits]] move traffic to the version that is doing better, which costs less during the test and makes the final estimate harder.

## Examples
Plan for a new version of the churn model behind an API:
1. **Shadow, 3 days.** Condition: p95 below 100 ms and no more errors than the current one.
2. **Canary at 5%, 5 days.** Condition: error rate below 2%.
3. **50%, two weeks**, as an A/B test of the cancellation rate.
4. **100%.** The previous version stays available for a month.

At any step, if more than 5% of the last 200 requests fail, the traffic returns to the previous version automatically.

## See also
[[Model Registry]], [[Model Serving API]], [[Data Drift and Model Monitoring]], [[CI-CD for Machine Learning]], [[Real-time vs Batch Deployment]], [[Z-Test for Proportions]], [[Multi-armed bandits]]
