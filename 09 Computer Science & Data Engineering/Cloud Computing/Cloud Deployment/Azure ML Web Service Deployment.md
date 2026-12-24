---
title: "Azure ML Web Service Deployment"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Classes 1 and 2, deploying a model with the Azure ML SDK"
unit: "Cloud Deployment"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud1.ipynb, Deployer.ipynb, API.ipynb and Model.ipynb; Microsoft Learn, Upgrade to v2"
tags: [cloud-computing, azure-ml, deployment]
---
## Definition
Azure Machine Learning can publish a registered model as a **web service** without writing the API. You give it a **scoring script** and a list of packages, and it builds the container, runs it and returns an address, the **scoring URI**.

The pieces used in class:

| Piece | What it says |
|---|---|
| Workspace | where everything is kept ([[Azure Machine Learning Workspace and Compute]]) |
| Registered model | the file with the trained model, with a name and version |
| Environment | the Python packages |
| `score.py` | how to load the model and answer |
| Deployment configuration | CPU and memory |

## Properties
### The contract of `score.py`
- `init()` runs **once**, when the container starts, and loads the model into a global variable.
- `run(raw_data)` runs in **each request**: it reads the JSON, predicts and returns something that can be written as JSON.

It is the same division as start-up and `POST /predict` in [[Model Serving API]].

### The class code uses the old version
The notebooks use SDK v1 (`azureml.core`, `Model.deploy`, `AciWebservice`). Its support ended on 30 June 2026. Services already created keep working, but new ones should use SDK v2 (`azure.ai.ml`), where the equivalent is the **managed online endpoint**.

| | v1 on Container Instances | v2 managed endpoint |
|---|---|---|
| Copies | one | several, with automatic scaling |
| Key required | **no, unless requested** | yes |
| Two versions at once | no | yes, dividing the traffic |

In v1 the default is `auth_enabled=False`: whoever knows the address can use the model, and it is paid by the owner.

### Training and service must agree
The service receives only numbers and names. It fails, or worse, gives a wrong answer, if:
- the columns arrive in another order or are missing;
- the preparation is not the same one (the class repeats the `drop` in both files);
- the version of scikit-learn is different ([[Model Serialization]]).

Saving the preparation and the model together in a scikit-learn `Pipeline` removes the second cause.

### Errors in the class notebooks
> [!warning] Details to correct before reusing the code
> - **`r2_score(pred, y_test)`** has the arguments reversed: the real values go first. The measure is not symmetric. With the housing data of the class, the correct value is 0.620 and the reversed one is 0.413.
> - **The churn model is perfect, 100%.** Its columns include `Complain`, whether the customer complained, which almost coincides with having left. If the complaint is registered at the moment of leaving, it is not known when predicting. A perfect result is a reason to look for leakage ([[Train-Validation-Test Split]]).
> - **The threshold is chosen with the test labels**: the number of positives is taken from `y_test`. It should come from training or validation data.
> - **A sigmoid after a linear regression** does not give probabilities. It keeps the order, so the classes with an adjusted threshold are the same, but for probabilities use [[Logistic Regression]].
> - **`except` returns the error with code 200**, so the client reads an error message as if it were a prediction.

### Cost
The service is charged while it exists, with or without requests. When finished: `service.delete()` in v1, `ml_client.online_endpoints.begin_delete(name=...)` in v2. For occasional predictions, batch is cheaper ([[Real-time vs Batch Deployment]]).

## Examples
The scoring script, tested locally by calling `init()` and `run()`:

```python
import json, os
import joblib
import pandas as pd

def init():
    global model
    model = joblib.load(os.path.join(os.environ["AZUREML_MODEL_DIR"], "model.joblib"))

def run(raw_data):
    rows = pd.DataFrame(json.loads(raw_data)["data"])
    rows = rows[model.feature_names_in_]        # fixes the order; fails if one is missing
    return {"result": model.predict(rows).tolist()}
```

Deployment with v2. The objects were created locally, but not sent to Azure:

```python
from azure.ai.ml.entities import (ManagedOnlineEndpoint, ManagedOnlineDeployment,
                                  Model, Environment, CodeConfiguration)

endpoint = ManagedOnlineEndpoint(name="housing-ep", auth_mode="key")
ml_client.online_endpoints.begin_create_or_update(endpoint).result()

deployment = ManagedOnlineDeployment(
    name="v1", endpoint_name="housing-ep",
    model=Model(path="model.joblib"),
    environment=Environment(
        image="mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu22.04",
        conda_file="conda.yml"),
    code_configuration=CodeConfiguration(code="src", scoring_script="score.py"),
    instance_type="Standard_DS2_v2", instance_count=1,
)
ml_client.online_deployments.begin_create_or_update(deployment).result()

endpoint.traffic = {"v1": 100}
ml_client.online_endpoints.begin_create_or_update(endpoint).result()
```

## See also
[[Azure Machine Learning Workspace and Compute]], [[Model Serving API]], [[Model Registry]], [[Model Serialization]], [[Real-time vs Batch Deployment]], [[Model Deployment Strategies]], [[Azure App Service]]
