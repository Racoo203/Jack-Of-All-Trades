---
title: "Azure ML Command Jobs"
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
A **command job** is the basic unit of remote work in Azure Machine Learning: *run this shell command, with this code, in this environment, on this compute*. The workspace stores the four ingredients together with the logs and outputs, so the job is its own record of what was done.

## Properties
### Anatomy
| Argument | Answers |
|---|---|
| `code` | which local folder is uploaded |
| `command` | what is executed inside it |
| `environment` | which image and packages it runs in |
| `compute` | which cluster executes it |
| `inputs` | which data and values it receives |
| `experiment_name`, `display_name` | how it is grouped and labelled |

### Life cycle
Submit, upload the code folder, build or fetch the environment image, wait for a node, run, store outputs, release the node. The first run with a new environment is slow because the image has to be built; later runs reuse it.

### Parameters come in through the command line
The script declares its arguments with `argparse`, and the job fills them with `${{inputs.name}}` placeholders. Nothing in the script is specific to Azure, so the same file runs on a laptop. Declaring `type=float` matters: arguments arrive as text, and without it `"0.1"` would reach the model as a string.

Because values live in `inputs` and not in the code, a tuning sweep can vary them without touching the script. See [[Hyperparameter Search]].

### Good habits
- Pin the environment to a version, not to "latest", so a rerun next year uses the same packages.
- Refer to registered data assets with a version, instead of a file inside `code`.
- Keep `code` small. Everything in the folder is uploaded, including forgotten datasets and secrets.

## Examples
Submitting the script from [[Notebook to Script Conversion]]:

```python
from azure.ai.ml import command, Input

job = command(
    code="./churn",
    command="python train.py --data ${{inputs.table}} "
            "--first_valid_month 2026-03 --trees ${{inputs.trees}}",
    inputs={
        "table": Input(type="uri_file", path="azureml:gym-churn-parquet:3"),
        "trees": 400,
    },
    environment="churn-env:5",
    compute="cpu-small",
    experiment_name="gym-churn",
    display_name="rf-400",
)
submitted = ml_client.jobs.create_or_update(job)
print(submitted.studio_url)
```

Reading a failure: "module not found" points to the environment; "file not found" to the inputs or the `code` folder; a job stuck in the queue to the compute (quota, or all nodes busy).

## See also
[[Notebook to Script Conversion]], [[MLflow Tracking]], [[Azure Machine Learning Workspace and Compute]], [[Querying MLflow Runs]], [[Machine Learning Pipelines]], [[Docker Containers]], [[Optuna]]
