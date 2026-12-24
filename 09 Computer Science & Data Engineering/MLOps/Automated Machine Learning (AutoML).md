---
title: "Automated Machine Learning (AutoML)"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps), Module 2"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Original text; topic outline from the Microsoft Learn MLOps path"
tags: [mlops, azure-ml]
---
## Definition
**AutoML** automates the search over preprocessing steps, algorithms and hyperparameters. Given a dataset $D$, a set of pipelines $\mathcal A$ with hyperparameter spaces $\Lambda_A$, and a validation loss $\mathcal L$, it approximates

$$
(A^*,\lambda^*)=\arg\min_{A\in\mathcal A,\ \lambda\in\Lambda_A}\ \frac1K\sum_{k=1}^K \mathcal L\big(A_\lambda;\,D^{(k)}_{train},D^{(k)}_{valid}\big).
$$

This is known as the CASH problem: *combined algorithm selection and hyperparameter optimisation*. It treats the choice of algorithm as one more hyperparameter. See [[Hyperparameter Search]].

## Properties
### What the user still decides
1. **The task and the data**: AutoML cannot tell that the target is wrong. See [[Machine Learning Problem Definition]].
2. **The primary metric**: it ranks the candidates, so it *is* the objective. Optimising accuracy on 4% churners will favour a model that never predicts churn.
3. **The budget**: total time, time per trial, number of trials, and how many run at once.
4. **The allowed algorithms**: exclude those that a policy forbids or that cannot be explained to the people affected.

For tables the candidates are the familiar ones: [[Logistic Regression]], [[Decision Tree]], [[Random Forest]], [[Naive Bayes Classifier]], [[Support Vector Machine]] and gradient-boosted trees. The final entry is often an ensemble of the best trials.

### The best validation score is biased upwards
With $m$ trials whose validation scores are $S_i=\mu_i+\varepsilon_i$, where $E[\varepsilon_i]=0$, the reported winner has

$$
E\big[\max_i S_i\big]\ \ge\ \max_i E[S_i]=\max_i \mu_i ,
$$

because the maximum is a convex function (Jensen). Part of the winning score is luck, and more trials means more luck. The remedy is a test set that the search never sees. See [[Train-Validation-Test Split]].

### Strengths and limits
Good for a strong baseline in an afternoon, and for showing that a hand-built model is not worth its complexity. It does not collect better data, invent domain features, detect leakage or check fairness.

## Examples
Budget first, then submit:

```python
from azure.ai.ml import automl

job = automl.classification(
    experiment_name="gym-churn-automl",
    compute="cpu-small",
    training_data=train,                 # an MLTABLE input
    target_column_name="cancelled_60d",
    primary_metric="AUC_weighted",       # not accuracy: classes are imbalanced
    n_cross_validations=5,
)
job.set_limits(timeout_minutes=90, max_trials=30, max_concurrent_trials=4)
job.set_training(blocked_training_algorithms=["KNN"])

run = ml_client.jobs.create_or_update(job)
```

Concurrency is capped by the cluster: asking for 4 parallel trials on a 2-node cluster just queues two of them.

**Selection bias in numbers.** Take 30 equally good models with true AUC $0.80$ and validation noise of standard deviation $0.01$. The expected maximum of 30 standard normals is about $2.04$, so the winner is expected to report about $0.82$ although no model is better than $0.80$.

## See also
[[AutoML Featurization]], [[MLflow Tracking]], [[Responsible AI Dashboard]], [[Model Selection Criteria for Regression]], [[Machine Learning]], [[Hyperparameter Search]], [[Cross-Validation]], [[Optuna]]
