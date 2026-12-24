---
title: "Azure Data Factory"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Workflow orchestration"
unit: "Cloud Data Services"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud Computing module page (Azure Data Factory); Microsoft Learn, Pipelines and activities"
tags: [cloud-computing, azure, etl, orchestration]
---
## Definition
**Azure Data Factory** is a service that moves data between systems and runs the steps in order, on a schedule. It *orchestrates*: the heavy work is normally done by another service, such as a database or Databricks. The ideas behind it (ETL and ELT, idempotence, validation) are in [[Data Ingestion for Machine Learning]].

| Piece | What it is |
|---|---|
| Linked service | a connection: where and with which identity |
| Dataset | a table or a file within that connection |
| Activity | one step: copy, transform or control |
| Pipeline | a group of activities with dependencies |
| Trigger | what starts it: a schedule, a new file, or a person |
| Integration runtime | the machine that does the work; one installed in the company can reach private systems |

## Properties
### Kinds of activity
- **Movement**: *Copy*, from one store to another.
- **Transformation**: a data flow drawn on screen, a Databricks notebook, a stored procedure.
- **Control**: *ForEach*, *If Condition*, *Lookup*, *Wait*.

### Dependencies
The pipeline is a directed acyclic graph. Each arrow has a condition on the previous activity: **Succeeded**, **Failed**, **Skipped** or **Completed** (either succeeded or failed). A message for failures goes on a *Failed* arrow.

An activity does not retry unless told to: the default is 0 retries, and the time limit is 12 hours. For a copy that should take five minutes, both defaults are wrong.

### Retrying requires idempotence
If a copy fails after writing half of the rows and is repeated, it duplicates them. The step must replace the day's partition or use a key to update, so that two runs leave the same as one.

### Incremental load
<!-- ADDED: canonical, not in source notes -->
Copying everything each night costs more every day. With a column that grows, such as the modification date, only what is new is copied:
1. read the last value copied, the **watermark** $w$;
2. read the current maximum $w'$;
3. copy the rows with $w<\text{modified}\le w'$;
4. save $w'$ only if step 3 finished well.

Fixing $w'$ *before* copying avoids losing rows that arrive during the copy. The method does not see deleted rows.

### When to use something else
For steps that are all Python in one project, [[Kedro]] or a script is simpler to test and review. Data Factory is useful when there are many different systems, or when the people who maintain it do not write code.

## Examples
**MySQL to Azure, every night.** A trigger at 02:00 starts the pipeline:
1. *Lookup* reads the watermark.
2. *Copy* takes the new orders from MySQL to `raw/2026/11/08/` in [[Object Storage]], through a runtime installed in the company.
3. *Databricks notebook* cleans and aggregates.
4. *Copy* loads the result in [[Azure SQL Database]].
5. *Stored procedure* saves the new watermark.
6. On *Failed*, an email.

The policy of step 2 in JSON:

```json
{
  "name": "CopyOrders",
  "type": "Copy",
  "dependsOn": [{ "activity": "ReadWatermark", "dependencyConditions": ["Succeeded"] }],
  "policy": { "timeout": "00:20:00", "retry": 2, "retryIntervalInSeconds": 60 }
}
```

## See also
[[Data Ingestion for Machine Learning]], [[Machine Learning Pipelines]], [[Azure Databricks]], [[Object Storage]], [[Azure SQL Database]], [[Azure Logic Apps]], [[Stored Procedure]]
