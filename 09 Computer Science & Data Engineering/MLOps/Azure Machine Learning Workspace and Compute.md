---
title: "Azure Machine Learning Workspace and Compute"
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
An **Azure Machine Learning workspace** is the top-level resource that groups everything a project produces: data references, environments, jobs, metrics, registered models and endpoints. **Compute** is the separate, billable hardware that jobs run on. The workspace is the record; compute is what does the work and can be deleted without losing the record.

## Properties
### What sits behind a workspace
Creating one also attaches a storage account (files and artifacts), a key vault (secrets), monitoring and, once an environment is first built, a container registry (images). The same workspace can be driven from three interfaces: the browser studio, the Python SDK and the command line. Work done in one is visible in the others.

### Kinds of compute
| Compute | Lifetime | Use |
|---|---|---|
| Compute instance | runs until stopped | one person's notebooks |
| Compute cluster | grows and shrinks between a minimum and maximum node count | training jobs, batch scoring |
| Serverless compute | created per job | jobs without managing a cluster |
| Kubernetes or managed endpoint | always on | real-time serving |

A cluster whose minimum is 0 costs nothing while idle, at the price of a start-up delay for the first job. An instance someone forgot to stop is the classic surprise on the bill.

### Choosing hardware
- **CPU or GPU**: GPUs pay off when the work is large dense matrix products, as in [[Neural Networks]]. Tree ensembles on moderate tables are normally fine on CPU.
- **Memory**: if the data has to fit in RAM, memory is the binding constraint, so choose a memory-optimised size rather than more cores.
- **One big node or many**: parallelism helps only the part $p$ of the job that can be split. By Amdahl's law the speed-up on $n$ nodes is $\dfrac{1}{(1-p)+p/n}$, which never exceeds $1/(1-p)$.

Measure utilisation before resizing: a GPU at 15% is usually waiting for data, and a bigger one will not help.

### Alternatives to Azure Machine Learning
- **Azure Databricks**: when the data already lives in Spark or is too large for one machine.
- **Microsoft Fabric**: when analytics, modelling and Power BI reporting should share one platform.
- **Prebuilt AI services**: when the task is generic, such as reading text in an image, and no custom model is needed.

## Examples
A training job is 90% parallelisable and takes 10 hours on one node. On 4 nodes the speed-up is $1/(0.1+0.9/4)=3.08$, so it takes about 3.25 hours but bills $4\times3.25=13$ node-hours instead of 10. Scaling out bought time, not money.

A cluster that switches itself off when idle:

```python
from azure.ai.ml.entities import AmlCompute

ml_client.compute.begin_create_or_update(AmlCompute(
    name="cpu-small",
    size="Standard_DS3_v2",
    min_instances=0,
    max_instances=4,
    idle_time_before_scale_down=180,   # seconds
))
```

## See also
[[Azure ML Command Jobs]], [[Automated Machine Learning (AutoML)]], [[Real-time vs Batch Deployment]], [[Machine Learning Problem Definition]], [[Azure Resource Hierarchy]], [[Azure ML Web Service Deployment]], [[Cloud Cost Management]]
