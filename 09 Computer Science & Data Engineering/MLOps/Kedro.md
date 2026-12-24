---
title: "Kedro"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Tools (MLflow, Optuna, Kedro, GitHub, Docker)"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Kedro documentation (1.x)"
tags: [mlops, pipelines, kedro]
---
## Definition
**Kedro** is an open-source Python framework for writing data and machine learning projects as [[Machine Learning Pipelines]]. It has three main pieces:
- **node**: a normal Python function with named inputs and outputs;
- **pipeline**: a set of nodes. Kedro works out the order from the names;
- **data catalog**: a file that says where each named dataset is and how to read and write it.

## Properties
### The order comes from the names
No step calls another. If a node produces `visits` and another one receives `visits`, the second goes after the first, however they are listed. Kedro refuses a pipeline with a cycle, or with two nodes that produce the same dataset.

### The catalog separates logic from files
```yaml
# conf/base/catalog.yml
events:
  type: pandas.JSONDataset
  filepath: data/01_raw/events.json
table:
  type: pandas.ParquetDataset
  filepath: data/03_primary/table.parquet
  versioned: true
```
The functions receive and return DataFrames and never mention a path. So:
- moving the data to the cloud changes the catalog and not the code;
- in the tests, small tables in memory are used;
- `versioned: true` keeps each saved copy under a date.

A dataset that is not in the catalog stays in memory and is lost at the end.

### Parameters and environments
Values in `conf/base/parameters.yml` are inputs called `params:name`. The `conf/local/` folder overrides `conf/base/` on each machine and is not in git: credentials go there.

### Useful commands
| Command | What it does |
|---|---|
| `kedro new` | creates a project with the standard structure |
| `kedro run` | runs the default pipeline |
| `kedro run --from-nodes=train` | resumes from a node |
| `kedro run --params=min_visits=3` | changes a parameter for this run |
| `kedro viz` | draws the graph (separate package) |

### What it does not do
It does not schedule runs, reserve machines or record experiments. It is combined with an orchestrator and with [[MLflow Tracking]]. For a project with two steps, a script is enough.

## Examples
```python
from kedro.pipeline import Pipeline, node

def count_visits(events):
    return events.groupby("member").size().rename("visits").reset_index()

def build_table(members, visits):
    table = members.merge(visits, on="member", how="left")
    return table.fillna({"visits": 0})

def low_activity(table, min_visits):
    return table[table["visits"] < min_visits]

pipeline = Pipeline([
    node(build_table, ["members", "visits"], "table", name="build_table"),
    node(count_visits, "events", "visits", name="count_visits"),
    node(low_activity, ["table", "params:min_visits"], "at_risk", name="low_activity"),
])
```
`build_table` is listed first and runs second, because it needs `visits`. The inputs that nobody produces (`events`, `members` and the parameter) must be in the catalog. With members 1, 2, 3, events of members 1, 1, 1, 2 and `min_visits = 2`, the result is members 2 (one visit) and 3 (none).

## See also
[[Machine Learning Pipelines]], [[Python Project Structure]], [[Data Ingestion for Machine Learning]], [[MLflow Tracking]]
