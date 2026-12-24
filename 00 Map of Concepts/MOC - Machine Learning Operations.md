---
subject: Machine Learning Operations
type: MOC
course_code: MA3001B
status: drafted
confidence: 0
tags:
  - moc
domain: Computer Science & Data Engineering
---
## Where the notes live

Course code `MA3001B` (final-semester MLOps module). Notes live by concept under `09 Computer Science & Data Engineering/MLOps/`.

The module follows two Microsoft Learn paths that prepare for the *Machine Learning Operations Engineer Associate* certification: one on classical machine learning operations (MLOps), one on generative AI operations (GenAIOps). The notes here are written in my own structure with their own examples (a gym predicting cancellations). For the original lessons, go to Microsoft Learn.

## Concept narrative

A model in a notebook helps one person once. MLOps is the set of habits that make it useful repeatedly: decide what to predict and why, get data to the model reliably, record every experiment, turn the winner into a script that anyone can rerun, deploy it in the mode its users need, and notice when it stops working. Each habit removes one reason a result could not be reproduced or trusted.

GenAIOps keeps the same loop and changes the objects in it. Prompts and agent definitions are versioned alongside code, and evaluation needs rubrics or model-based graders because there is seldom a single right answer.

## Concept map

### Course 1. MLOps
**Module 1, before training** ([[1.1 Get started with machine learning in Azure]])
- [[Machine Learning Problem Definition]]: unit, target, decision, success criterion; act when $p>c_{FP}/(c_{FP}+c_{FN})$
- [[Data Ingestion for Machine Learning]]: ETL or ELT; idempotent, point-in-time correct pipelines
- [[Azure Machine Learning Workspace and Compute]]: the record versus the hardware; Amdahl's law
- [[Real-time vs Batch Deployment]]: decided by when the prediction is consumed

**Module 2, experimenting** ([[1.2 Experiment with Azure Machine Learning]])
- [[AutoML Featurization]]: preprocessing is part of the searched pipeline
- [[Automated Machine Learning (AutoML)]]: the CASH problem; the winner's score is biased upwards
- [[MLflow Tracking]]: experiments, runs, parameters, metrics, artifacts
- [[Responsible AI Dashboard]]: error analysis, explanations, counterfactuals, causal analysis

**Module 3, from notebook to job** ([[1.3 Run training scripts and track models with MLflow in Azure Machine Learning]])
- [[Notebook to Script Conversion]]: explicit inputs, testable functions
- [[Azure ML Command Jobs]]: code + command + environment + compute
- [[Querying MLflow Runs]]: `search_runs` and its filter language

**Modules 4 to 7, automating and deploying**
- [[Optuna]]: sweeps where each trial is chosen from the previous ones; TPE maximises $\ell(x)/g(x)$; pruning
- [[Machine Learning Pipelines]]: steps as a DAG; caching; critical path
- [[CI-CD for Machine Learning]]: tests of code, data and model; retraining from GitHub Actions
- [[Model Registry]]: fixed versions, movable aliases; rollback is moving a pointer
- [[Model Deployment Strategies]]: shadow, canary, A/B; how long a canary must last
- [[Data Drift and Model Monitoring]]: $P(X)$ or $P(Y\mid X)$ changed; PSI and its noise $\approx(B-1)/n$

### Course 2. GenAIOps
- [[GenAIOps]]: what changes with respect to MLOps; versioning prompts; agents
- [[LLM Evaluation]]: code, people or a model as graders; Cohen's kappa; how many cases
- [[LLM Fine-Tuning]]: when it is worth it; LoRA, $W'=W+\frac{\alpha}{r}BA$
- [[LLM Observability]]: traces, latency in two parts, token cost that grows with the square of the steps

### Class topics and project tools
The class contents were Python projects, pipelines, containers, dashboards and deployment.
- [[Python Project Structure]]: `pyproject.toml`, lock file, `src/`
- [[Git and GitHub Workflow]]: the history as a graph; branches and pull requests
- [[Kedro]]: nodes, pipeline and data catalog
- [[Docker Containers]]: image versus container; layers and cache
- [[Model Dashboards]]: design from the decision; Streamlit
- [[Model Serving API]]: FastAPI; validation; tail latency

## Key dependency chains

```
Problem definition -> Data ingestion -> Featurization -> AutoML (baseline)
                                                     \-> Notebook + MLflow
                                                              |
                              Script conversion <- chosen approach
                                     |
                               Command job + MLflow -> Query runs -> Responsible AI checks
                                                                          |
                                                              Real-time or batch deployment

Python project + Git -> Pipeline (Kedro) -> Registry -> API in a container -> Canary -> Monitoring
        ^                                                                                |
        +------------------------- CI/CD, retraining <-----------------------------------+
```

## Open questions
- [x] Modules 4 to 7 of Course 1 and all of Course 2: notes added 2026-12-23, from general knowledge, because the class left no slides.
- [ ] The Dockerfile and the GitHub Actions workflow were checked for syntax only, not run.
- [ ] Azure SDK snippets follow SDK v2 and were not run against a live workspace.
