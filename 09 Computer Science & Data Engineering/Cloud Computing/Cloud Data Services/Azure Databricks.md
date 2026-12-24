---
title: "Azure Databricks"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Azure Databricks"
unit: "Cloud Data Services"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud Computing module page (Azure Databricks); Apache Spark documentation"
tags: [cloud-computing, azure, spark, distributed-computing]
---
## Definition
**Azure Databricks** is a managed platform for working with data in notebooks on a group of machines. Its engine is **Apache Spark**, which divides a table into **partitions** and processes them at the same time on several machines (a **cluster**).

- The **driver** plans the work.
- The **executors** do it, one task per partition.

It is worth it when the data do not fit in one machine. For a few gigabytes, [[Pandas DataFrames]] on a computer are simpler and often faster.

## Properties
### Nothing runs until it is needed
- A **transformation** (`filter`, `select`, `groupBy`) only adds a step to the plan.
- An **action** (`show`, `count`, `write`) runs the plan.

Seeing it whole, Spark can improve it: filter earlier, read only the columns that are used. A consequence is that an error in the data appears at the action, far from the line that caused it. And a table used by two actions is computed twice, unless it is saved in memory with `cache()`.

### Narrow and wide steps
| | Narrow | Wide |
|---|---|---|
| Each output needs | one input partition | many partitions |
| Examples | `filter`, `withColumn` | `groupBy`, `join`, `orderBy` |
| Traffic between machines | none | a **shuffle** |

The shuffle is usually the slow part. For sums and counts, Spark first aggregates inside each partition and sends only the partial results. With $P$ partitions and $G$ groups, at most $PG$ rows travel instead of all of them. It is possible because the sum is associative and commutative. A median does not have this property.

### Joining with a small table
If one table is small, it is copied complete to every executor (**broadcast join**) and the large one does not move.

### Skew
A stage ends when its slowest task ends. If one customer has 40% of the rows, the task with that customer decides the time, and adding machines does not help.

### Delta tables
<!-- ADDED: canonical, not in source notes -->
A folder of files has no transactions: whoever reads during a write sees half of it. **Delta Lake** adds a log of changes that gives atomic writes ([[Database Transaction]]) and allows reading an earlier version, which is useful to reproduce a training.

## Examples
Run with PySpark 4.3 on one machine:

```python
from pyspark.sql import functions as F

sales = spark.createDataFrame(
    [("N", 120.0), ("S", 80.0), ("N", 30.0), ("S", None), ("E", 50.0)],
    ["region", "amount"],
)
out = (
    sales.filter(F.col("amount").isNotNull())
         .groupBy("region")
         .agg(F.sum("amount").alias("total"), F.count("*").alias("n"))
         .orderBy(F.desc("total"))
)
out.show()      # N 150 2,  S 80 1,  E 50 1
```

Up to `out.show()` nothing has been computed. `out.explain()` prints the plan, in which the two *Exchange* lines are the shuffles, one for `groupBy` and one for `orderBy`, and `partial_sum` is the aggregation before the first one.

> [!warning] `collect()` and `toPandas()`
> Both bring the whole table to the driver. With a large table they exhaust its memory. Aggregate or limit first.

## See also
[[Pandas DataFrames]], [[Object Storage]], [[Azure Data Factory]], [[SQL Aggregate Functions]], [[SQL Joins]], [[MLflow Tracking]], [[Azure Machine Learning Workspace and Compute]]
