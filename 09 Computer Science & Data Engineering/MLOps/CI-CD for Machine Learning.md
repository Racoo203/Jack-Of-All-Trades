---
title: "CI/CD for Machine Learning"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps)"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "GitHub Actions documentation; Breck et al., The ML Test Score (IEEE Big Data 2017)"
tags: [mlops, ci-cd, testing]
---
## Definition
- **Continuous integration** (CI): every change to the code is tested automatically before it is merged.
- **Continuous delivery** (CD): what passes the tests is packaged and ready to deploy, or is deployed on its own.
- **Continuous training** (CT): the model is trained again when the data changes, a schedule says so or monitoring raises an alarm.

The third is specific to machine learning. In ordinary software the behaviour changes only when the code changes; here it also changes with the data.

## Properties
### What is tested
| Level | Example | When |
|---|---|---|
| Code | a function gives the expected result on a table of 5 rows | every change |
| Data | columns, types, ranges, missing values | each new batch |
| Training | the model can memorise 20 rows; the loss goes down | every change, on a sample |
| Model | it beats the baseline and the current model; it does not fail in any group | before registering |
| Service | the API starts and answers an example | before deploying |

A complete training is slow and expensive, so it is not run for each change. A small sample is enough to find programming errors.

### Comparing with the current model
The new one is accepted if it improves the metric by more than the noise. A **paired** comparison, on the same cases, is much more precise than comparing two separate averages, because the difficulty of each case cancels out. A fixed threshold ("AUC > 0.80") lets a worse model pass if the current one is at 0.85.

The same test set used to decide many times ends up being learned. It has to be renewed from time to time.

### When to retrain
- **On a schedule**: simple, and it may be late or unnecessary.
- **On a signal**: when drift or the error passes a limit ([[Data Drift and Model Monitoring]]).
- **On enough new data**.

In all cases the pipeline produces a *candidate*. Publishing it is a separate decision, with a person if a mistake would be serious.

### GitHub Actions
A **workflow** is a YAML file in `.github/workflows/`. An event (`push`, `pull_request`, `schedule`, `workflow_dispatch`) starts **jobs**, each on a clean machine, made of **steps**. Jobs run in parallel unless `needs` orders them. Credentials are stored as *secrets* and not in the file. They are not given to PRs from forks, because these run code written by others.

## Examples
```yaml
name: ci
on:
  pull_request:
  schedule:
    - cron: "0 6 * * 1"          # Mondays, 06:00 UTC

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: pip
          cache-dependency-path: requirements.lock
      - run: pip install -r requirements.lock && pip install --no-deps -e .
      - run: pytest

  retrain:
    if: github.event_name == 'schedule'
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.13"
      - run: pip install -r requirements.lock && pip install --no-deps -e .
      - run: churn-train --config conf/params.yml --register-as challenger
        env:
          MLFLOW_TRACKING_URI: ${{ secrets.MLFLOW_TRACKING_URI }}
```
Every PR runs only `test`. On Mondays `retrain` runs as well and registers a candidate ([[Model Registry]]), without replacing the one in use.

A test that a wrong model does not pass:
```python
def test_memorises_a_small_sample():
    X, y = sample.drop(columns="target"), sample["target"]
    assert make_model().fit(X, y).score(X, y) > 0.95
```

## See also
[[Git and GitHub Workflow]], [[Model Registry]], [[Model Deployment Strategies]], [[Data Drift and Model Monitoring]], [[Machine Learning Pipelines]], [[Docker Containers]], [[LLM Evaluation]], [[Test Case Design]]
