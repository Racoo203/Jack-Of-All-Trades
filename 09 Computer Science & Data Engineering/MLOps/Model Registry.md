---
title: "Model Registry"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps)"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "MLflow documentation (3.x)"
tags: [mlops, mlflow, deployment]
---
## Definition
A **model registry** is a catalogue of trained models: each has a name and numbered versions, and it is known which one is in use. It connects *training*, which produces candidates, with *deployment*, which asks for "the current model" without knowing which it is.

For each version it stores the files of the model, the run that produced it (and with it data, code and parameters), and labels.

## Properties
### Experiment tracking is not a registry
[[MLflow Tracking]] stores *all* the attempts, most of which are discarded. The registry stores the few that could be used. Passing from one to the other is a decision.

### Versions are fixed, aliases move
Version 3 is always the same model. An **alias** is a name that points to a version and can change:
- `champion`: the one in use;
- `challenger`: the candidate.

The service loads `models:/gym-churn@champion`. Promoting a model means moving the alias, and going back means moving it again, with no change in the code of the service. MLflow used to have fixed stages (*Staging*, *Production*); aliases replace them.

The service reads the alias when it loads the model. After moving it, the service has to be restarted, or check from time to time.

### What to check before promoting
1. It beats the champion on the *same* test data, by a margin greater than the noise.
2. It does not get worse in the groups that matter ([[Responsible AI Dashboard]]).
3. It has a **signature**: names and types of the inputs.
4. It meets the latency and size limits.
5. Someone is responsible for it, and it says what it is for and what it is not (*model card*).

### Traceability
With a prediction stored next to the version that made it, one can go back: prediction → version → run → code and data. If a link is missing, "why did the model say this?" has no answer.

## Examples
```python
import mlflow
from mlflow import MlflowClient

with mlflow.start_run():
    info = mlflow.sklearn.log_model(model, name="model")

version = mlflow.register_model(info.model_uri, "gym-churn")

client = MlflowClient()
client.set_registered_model_alias("gym-churn", "challenger", version.version)

# after the checks
client.set_registered_model_alias("gym-churn", "champion", version.version)

# in the service: always the same line
current = mlflow.sklearn.load_model("models:/gym-churn@champion")
```

## See also
[[MLflow Tracking]], [[Querying MLflow Runs]], [[Model Deployment Strategies]], [[Model Serving API]], [[CI-CD for Machine Learning]], [[Model Card]], [[Data Lineage]], [[Model Serialization]]
