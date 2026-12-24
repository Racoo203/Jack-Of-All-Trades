---
subject: Cloud Computing
type: MOC
course_code: MA3001B
course_name_es: "Desarrollo de proyectos de ingeniería matemática - Módulo Cómputo en la Nube"
domain: Computer Science & Data Engineering
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - cloud-computing
  - final-semester
---
## Where the notes live
Most notes are in `09 Computer Science & Data Engineering/Cloud Computing/`. The federated learning notes are in `06 Machine Learning & AI/Machine Learning/Federated Learning/`, and [[Model Serialization]] is in `09/Python for Data Science/`. The class as a whole is indexed in [[MOC - Final Semester Data Science Modules]].

```base
views:
  - type: table
    name: "Cloud Computing notes"
    filters:
      and:
        - 'note.course_unit.startsWith("Cloud Computing")'
    groupBy:
      property: note.unit
      direction: ASC
    order:
      - file.name
      - note.status
      - note.course_unit
```

## Concept narrative
The module follows one task to the end: a model trained on a laptop has to answer requests from other people. For that it is saved to a file, wrapped in an API, packed in a container and run on somebody else's machines, next to a database that also lives there. Around that path are the questions of any rented system: who is responsible for what, how it grows, how it is watched and what it costs.

The last activity reverses the direction. In federated learning the data stay where they are and the model travels.

No slides are available for this module. The content comes from the official topic list, the activities, the class notebooks and the project repository, completed with general knowledge. Azure limits and tiers were checked in Microsoft's documentation in December 2026, and they change often.

## Concept map
### Cloud fundamentals
- [[Cloud Computing]]: five characteristics; why pooling is cheaper, $n\mu+z\sqrt n\,\sigma$; buy or rent.
- [[Cloud Service Models]]: IaaS, PaaS, SaaS; who manages each layer.
- [[Azure Resource Hierarchy]]: tenant, subscription, resource group; delete by group.
- [[Cloud Scalability]]: up or out; $n'=\lceil nu/u^*\rceil$; availability.
- [[Cloud Cost Management]]: reserved or per use, $q^*=F/v$; a budget does not stop anything.
- [[Cloud Monitoring]]: metrics, logs, traces; alerts; error budget.
- [[Cloud Security]]: shared responsibility, managed identity, network rules. General ideas in [[Access Control]] and [[Secrets Management]].

### Data services
- [[Object Storage]]: Azure Blob Storage; prefixes, tiers, ETag.
- [[Azure SQL Database]]: managed SQL Server; `pyodbc`, retries, parameters.
- [[Azure Data Factory]]: pipelines, dependencies, incremental load.
- [[Azure Databricks]]: Spark; lazy plans, shuffles, skew.

### Deployment and integration
- [[Model Serialization]]: `pickle` and `joblib`; why loading can run code.
- [[FastAPI]]: typed requests; `def` or `async def`; Uvicorn and Gunicorn.
- [[Azure App Service]]: container to web address; port, address, permission.
- [[Azure ML Web Service Deployment]]: `init()` and `run()`; from SDK v1 to v2; errors in the class notebooks.
- [[Serverless Computing]]: Azure Functions; cold start, $e^{-\lambda\tau}$.
- [[Azure Logic Apps]]: workflows between applications.

### Federated learning
- [[Federated Learning]]: $\min_w\sum_k\frac{n_k}{n}F_k(w)$; non-IID data, privacy, traffic.
- [[Federated Averaging (FedAvg)]]: $w=\sum_k\frac{n_k}{n}w^k$; client drift; the shared start.
- [[Neuron Matching for Model Averaging]]: permutations; an assignment problem.
- [[Adaptive Federated Optimization]]: FedOpt and FedAdam.

### Shared with the MLOps module
[[Docker Containers]], [[Model Serving API]], [[Model Registry]], [[Model Deployment Strategies]], [[Real-time vs Batch Deployment]], [[Data Ingestion for Machine Learning]], [[Azure Machine Learning Workspace and Compute]], [[Data Drift and Model Monitoring]]. Index: [[MOC - Machine Learning Operations]].

## Key dependency chains
```
Model Serialization -> FastAPI -> Docker Containers -> Azure App Service
                                                    -> Azure ML Web Service Deployment
Cloud Computing -> Cloud Service Models -> Serverless Computing -> Azure Logic Apps
                -> Azure Resource Hierarchy -> Cloud Cost Management
                -> Cloud Scalability -> Cloud Monitoring
Object Storage + Azure SQL Database -> Azure Data Factory -> Azure Databricks
Stochastic Gradient Descent -> FedAvg -> Neuron Matching, Adaptive Federated Optimization
```

## Exam focus
The module was graded with activities and not with an exam. What they asked for:
- deploy a trained model in Azure and call it from another program;
- connect Python to an Azure SQL database and train on it;
- write an API with FastAPI, put it in a container and publish it;
- organise the code so that each file does one thing, with `main.py` calling the rest ([[Notebook to Script Conversion]]);
- compare FedAvg with two other ways of combining models, and explain which is better and why.

## Glossary (ES → EN)
| Spanish | Note |
|---|---|
| Cómputo en la nube | [[Cloud Computing]] |
| Grupo de recursos | [[Azure Resource Hierarchy]] |
| Almacenamiento de objetos | [[Object Storage]] |
| Orquestación de flujos de trabajo | [[Azure Data Factory]] |
| Despliegue | [[Azure App Service]], [[Azure ML Web Service Deployment]] |
| Funciones sin servidor | [[Serverless Computing]] |
| Aprendizaje federado | [[Federated Learning]] |
| Responsabilidad compartida | [[Cloud Security]] |

## Open questions
- [ ] The topic list includes Blob Storage, Data Factory, Databricks, Functions, Logic Apps, monitoring, cost and security, but no activity uses them. Were they covered in class?
- [ ] The class video linked in the evaluation activity was not watched.
- [ ] The `az` commands and the Azure ML deployment were not run against a real subscription.
- [ ] FedAdam lost to FedAvg with equal clients. Would it win with non-IID ones? The project did not test it.
