---
title: "MLflow Tracking"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps), Modules 2-3"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Original text; topic outline from the Microsoft Learn MLOps path"
tags: [mlops, azure-ml]
---
## Definition
**MLflow Tracking** is the open-source logging component of MLflow. It stores, for every execution of training code, enough to compare it with others and to reproduce it. The data model has two levels:

- an **experiment** is a named collection of runs that answer the same question;
- a **run** is one execution, holding **parameters** (inputs, stored as text), **metrics** (numbers, optionally one value per step), **tags** and **artifacts** (files such as plots or the model).

Runs are written to a **tracking store**. It can be a local folder, a server, or an Azure Machine Learning workspace.

## Properties
### Two ways to log
| | Autologging | Manual logging |
|---|---|---|
| Call | `mlflow.autolog()` before `fit` | `mlflow.log_param`, `log_metric`, `log_artifact`, … |
| Records | what the framework integration chooses | exactly what you name |
| Risk | noise, and no knowledge of your business metric | forgetting something |

They combine well: autologging for the routine values, manual calls for the metric the problem definition names. Autologging covers the common libraries, including scikit-learn, XGBoost, LightGBM, PyTorch and Keras.

### Choosing the right call
- An input you chose goes in `log_param`; a number you measured goes in `log_metric`. Swapping them makes later filtering awkward, because parameters are compared as strings.
- For a learning curve, pass `step`: `mlflow.log_metric("loss", value, step=epoch)`.
- `log_figure` takes a matplotlib figure directly; `log_artifact` takes any file already on disk; `log_model` stores the model with its environment so it can be reloaded.

### Connecting to Azure Machine Learning
The `azureml-mlflow` package lets MLflow write to a workspace.

- On a compute instance or in a submitted job, the destination is preset.
- On your own machine, point MLflow at the workspace once per session with `mlflow.set_tracking_uri(...)`, using the URI the workspace reports.
- In a job, both packages must be in the job's environment, or the import fails on the remote node. See [[Azure ML Command Jobs]].

### What makes a run reproducible
Parameters alone are not enough. Also record the data version, the code version (git commit), the random seed and the environment. Without the data version, two runs with different scores cannot be attributed to the model.

## Examples
Three regularisation strengths, one run each, with the metric the front desk cares about logged by hand:

```python
import mlflow, numpy as np
from sklearn.linear_model import LogisticRegression

mlflow.set_experiment("gym-churn")
mlflow.sklearn.autolog(log_models=False)

def precision_at_k(y_true, score, k=50):
    top = np.argsort(score)[::-1][:k]
    return float(np.asarray(y_true)[top].mean())

for C in (0.01, 0.1, 1.0):
    with mlflow.start_run(run_name=f"logreg-C{C}"):
        mlflow.set_tag("data_version", "gym-churn-train:3")
        clf = LogisticRegression(C=C, max_iter=500).fit(X_tr, y_tr)
        p = clf.predict_proba(X_va)[:, 1]
        mlflow.log_metric("precision_at_50", precision_at_k(y_va, p))
```

## See also
[[Querying MLflow Runs]], [[Azure ML Command Jobs]], [[Automated Machine Learning (AutoML)]], [[Notebook to Script Conversion]], [[Hyperparameter Search]], [[Model Registry]], [[Optuna]], [[Git and GitHub Workflow]]
