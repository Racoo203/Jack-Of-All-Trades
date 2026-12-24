---
title: "Data Ingestion for Machine Learning"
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
**Data ingestion** moves data from the systems that produce it to a store the training code can read, in a known schema and on a known schedule. The usual implementation is a **pipeline**: a directed acyclic graph of steps, each reading the output of earlier ones.

## Properties
### Three questions to settle first
1. **Where does it originate?** An application database, a log stream, a sensor, a third-party file.
2. **What shape is it in?** *Structured* (fixed columns), *semi-structured* (self-describing, such as JSON) or *unstructured* (images, audio, free text).
3. **What shape does the model need?** For tabular models, one row per unit of prediction.

The pipeline is the path from the answer to 2 to the answer to 3.

### ETL and ELT
Both extract (E), transform (T) and load (L). They differ in where the transformation runs.

| | ETL | ELT |
|---|---|---|
| Transform happens | before loading | inside the destination |
| Raw data kept | often not | yes |
| Suits | strict schemas, sensitive fields removed early | cheap storage, changing requirements |

For machine learning, keeping the raw copy matters: a new feature idea can then be computed on past data without collecting it again.

### Properties of a good pipeline
- **Idempotent**: running the same day twice gives the same result, not duplicate rows. Overwriting a dated partition achieves this; blind appending does not.
- **Point-in-time correct**: each training row uses only information available at its own prediction date.
- **Validated**: row counts, null rates and ranges are checked before the data is published.
- **Versioned**: a trained model can name the exact data it saw.

### Azure components
Orchestration can be done in Azure Synapse Analytics, Azure Databricks or Azure Machine Learning pipelines, with Blob Storage or a data lake as the store in between. The design above does not depend on that choice.

## Examples
Turnstiles at a gym emit one JSON event per entry:

```json
{"member": 412, "gate": "A", "ts": "2026-03-02T07:58:11"}
```

The churn model needs one row per member and month, so the events are parsed and aggregated:

```python
import pandas as pd

events = pd.read_json("turnstile/2026-03.jsonl", lines=True, convert_dates=["ts"])
events["month"] = events["ts"].dt.to_period("M")

visits = (events.groupby(["member", "month"])
                .agg(visits=("ts", "size"), last_visit=("ts", "max"))
                .reset_index())
```

Members with no visits produce no events, so they are missing from `visits`. They must be added back by a left join from the membership table, with `visits = 0`. They are exactly the members most likely to leave.

## See also
[[Machine Learning Problem Definition]], [[AutoML Featurization]], [[Feature Engineering]], [[Missing Data Handling]], [[Data Scaling and Standardization]], [[Machine Learning Pipelines]], [[Kedro]], [[Data Quality]], [[Azure Data Factory]], [[Object Storage]], [[Azure Databricks]]
