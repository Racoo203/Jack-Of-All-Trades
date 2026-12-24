---
title: "Querying MLflow Runs"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps), Module 3"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Original text; topic outline from the Microsoft Learn MLOps path"
tags: [mlops, azure-ml]
---
## Definition
Once runs are logged with [[MLflow Tracking]], **querying** selects and compares them in code. The central function is `mlflow.search_runs`, which returns a pandas DataFrame with one row per run and columns named by kind: `params.C`, `metrics.auc`, `tags.data_version`, `start_time`, `status`.

## Properties
### Filter language
`filter_string` is a small [[SQL]]-like language.

- Each term is `<kind>.<name> <operator> <value>`, for example `metrics.auc > 0.8`.
- Terms are joined with `and`. There is no `or`: run two queries and concatenate.
- **Parameters and tags are strings**, so their values need quotes and only equality and pattern matching apply: `params.C = '0.1'`. Metrics are numbers, take no quotes and allow `<` and `>`.
- Names with spaces or dots need backticks.

### Ordering, limits and scope
- `order_by=["metrics.auc DESC"]` sorts; `max_results` truncates after sorting.
- Without `order_by`, the most recent runs come first.
- `experiment_names=[...]` searches several experiments at once; `mlflow.search_experiments()` lists the available ones.

### Studio or code?
The Azure Machine Learning studio shows the same runs as tables and charts and is quicker for looking at one run. Code is better when the comparison must be repeated, tested or put in a report. In Azure's vocabulary a *job* corresponds to an MLflow *run*.

### Pitfalls
- A crashed run can still hold partial metrics. Filter on `attributes.status = 'FINISHED'`.
- Picking the maximum over many runs overstates performance, for the reason given in [[Automated Machine Learning (AutoML)]].
- Runs on different data versions are not comparable. Filter on the data tag first.

## Examples
Best finished run on a given data version, then load its model:

```python
import mlflow

runs = mlflow.search_runs(
    experiment_names=["gym-churn"],
    filter_string="attributes.status = 'FINISHED' and tags.data_version = 'gym-churn-train:3'",
    order_by=["metrics.precision_at_50 DESC"],
    max_results=5,
)
print(runs[["run_id", "params.C", "metrics.precision_at_50"]])

best = runs.loc[0, "run_id"]
model = mlflow.sklearn.load_model(f"runs:/{best}/model")   # needs a logged model
```

To filter on a numeric parameter such as $C<1$, convert after the query: `runs[runs["params.C"].astype(float) < 1]`.

## See also
[[MLflow Tracking]], [[Azure ML Command Jobs]], [[Automated Machine Learning (AutoML)]], [[Model Registry]]
