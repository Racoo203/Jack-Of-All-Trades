---
title: "Data Lineage"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Responsabilidad, Transparencia e Impacto Legal"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "OpenLineage documentation"
tags: [data-governance, traceability]
---
## Definition
**Data lineage** is the record of where each piece of data comes from, what was done to it and where it is used. It is a directed acyclic graph: the nodes are datasets, processes, models and reports, and an arrow means "was used to produce".

**Traceability** is being able to follow it: from a number in a report back to its sources, or from a source forward to everything that depends on it.

## Properties
### Two directions
| Direction | Question | Use |
|---|---|---|
| Backwards | where does this number come from? | explain, audit, find the cause of an error |
| Forwards | what breaks if this changes? | plan changes, eliminate data, warn |

Both are searches in a graph, and cost $O(V+E)$ ([[Breadth First Search]], [[Depth First Search]]).

### Level of detail
- **Table**: easy to obtain, and enough for most cases.
- **Column**: says which variables of a model use `age`. Needed for privacy and for precise impact.
- **Row**: which records produced this result. Expensive; only where the law requires it.

### How it is obtained
1. **By hand**: out of date within weeks.
2. **By reading the code**: parsing the SQL. It misses what is generated while running.
3. **While running**: each process reports what it read and what it wrote. It is the most reliable. OpenLineage is an open standard for these messages.

With a tool where each step declares inputs and outputs, such as [[Kedro]], the graph already exists.

### What to keep to reproduce a result
Version of the data, version of the code, parameters, environment and random seed. If one is missing, the result may not come out the same. For the data, a hash of the content is enough to *detect* that they changed, but not to recover them. For that the versions have to be kept.

### Consistency of a model's results
Having the same version of everything, the model must give the same answer to the same input. If it does not, common causes are: features calculated in two places ([[Real-time vs Batch Deployment]]), a source that was updated in between, operations on a GPU that are not deterministic, or a generative model with random sampling.

## Examples
```
crm.members ─────┐
                 ├─> features_v7 ─> gym-churn v3 ─> scores ─> front desk dashboard
door.events ─────┘        │
                          └─────────────────────────> monthly report
```
**Forwards.** The door system changes `entry_time` from local time to UTC. Everything to its right is affected, including the monthly report, which nobody would have remembered.

**Backwards.** A member asks why they were called. Dashboard → scores of Monday → model v3 → features_v7 → 2 visits in the last month. The answer takes minutes if each prediction kept its version.

```python
def downstream(graph, start):
    seen, pending = set(), [start]
    while pending:
        for child in graph.get(pending.pop(), []):
            if child not in seen:
                seen.add(child)
                pending.append(child)
    return seen
```

## See also
[[Data Governance]], [[Data Lifecycle]], [[Machine Learning Pipelines]], [[MLflow Tracking]], [[Model Registry]], [[Model Card]], [[Graph Codifying]]
