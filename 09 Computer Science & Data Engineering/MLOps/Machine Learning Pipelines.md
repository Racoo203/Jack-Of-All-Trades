---
title: "Machine Learning Pipelines"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Pipelines"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [mlops, pipelines]
---
## Definition
A **machine learning pipeline** is the path from raw data to a usable model or prediction, written as separate steps with declared inputs and outputs. The steps form a **directed acyclic graph** (DAG): an arrow $A\to B$ means that $B$ needs something that $A$ produces.

```
events ──> count_visits ──┐
                          ├─> build_table ─> split ─> train ─> evaluate ─> register
members ──────────────────┘
```

The word also has a narrower meaning: scikit-learn's `Pipeline` chains transformations and a model inside *one* object. It prevents leakage inside cross-validation, and it usually lives inside the *train* step of the wider pipeline.

## Properties
### Order of execution
If the graph has no cycles there is always a valid order (**topological order**). *Proof.* A finite graph without cycles has a node with no incoming arrows: otherwise, going backwards from any node would never end, and some node would repeat, forming a cycle. Run that node, remove it, and repeat with the rest. $\blacksquare$

Steps with no path between them can run in parallel. With unlimited machines, the total time is that of the longest path (**critical path**), and speeding up a step outside it gains nothing.

### Compared with one long script
| | One script | Pipeline |
|---|---|---|
| Failure in the last step | start again | resume from that step |
| A change in `train` | everything runs | earlier results are reused |
| Hardware | the same for everything | a GPU only for training |
| Team | one file for all | one step per person |

### Properties of a good step
- **Deterministic**: the same inputs give the same output. Fix the random seeds.
- **Idempotent**: running it twice leaves the same state as running it once.
- **Explicit**: it reads and writes only what it declares.

These three make **caching** safe: store the output under a hash of *code + parameters + inputs*, and skip the step if the hash already exists. A step that reads today's date or an undeclared file breaks the cache without any error.

### Training and prediction share steps
The prediction pipeline repeats the preparation of the data and replaces *train* with *load the model*. Both must use the same code for the features, or there will be training-serving skew ([[Real-time vs Batch Deployment]]).

### Checks between steps
Put a step that stops the pipeline after the data (row counts, ranges, missing values) and another after evaluation (is it better than the model in use?). A failed pipeline is better than a bad model published automatically.

### Tools
[[Kedro]] structures the code of the pipeline. Orchestrators such as Airflow, Prefect or Azure ML pipelines decide *when* and *where* it runs, retry failures and keep a history. They can be combined.

## Examples
**Critical path.** In the graph above, let the times in minutes be: count_visits 20, build_table 5, split 1, train 30, evaluate 2, register 1. All the steps are on one path, so the total is 59 and no parallelism helps. If training is replaced by three alternative models in parallel (30, 12 and 8 minutes), the total is still 59 instead of $59+12+8=79$.

**Caching.** Changing only a hyperparameter of `train` runs train, evaluate and register: 33 minutes instead of 59.

## See also
[[Kedro]], [[Data Ingestion for Machine Learning]], [[Azure ML Command Jobs]], [[CI-CD for Machine Learning]], [[Model Registry]], [[CRISP-DM]]
