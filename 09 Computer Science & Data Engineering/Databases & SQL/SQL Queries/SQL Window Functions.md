---
title: "SQL Window Functions"
domain: "Computer Science & Data Engineering"
course: "Databases & SQL"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Databases & SQL, Subqueries, Window Functions & CTEs"
unit: "SQL Queries"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B deck 05-06, Subqueries, Window Functions & CTEs; MySQL 8.0 Reference Manual, Window Functions"
tags: [databases-sql, sql, queries, window-functions]
---
## Definition
A **window function** computes a value for each row from a set of related rows, its **window**, **without collapsing them**. A `GROUP BY` returns one row per group. A window function returns every row, with an extra column.

```sql
function() OVER (
    PARTITION BY columns     -- independent groups
    ORDER BY columns         -- order inside each group
    frame                    -- which rows around the current one
)
```
With `OVER ()` empty, the window is the whole result. MySQL supports window functions since version 8.0.

## Properties
### Ranking functions
For rows sorted by a column $v$ in descending order inside a partition:

| Function | Value for a row with $v_i$ | Ties |
|---|---|---|
| `ROW_NUMBER()` | its position 1, 2, 3, ... | broken arbitrarily |
| `RANK()` | $1+\#\{j:v_j>v_i\}$ | same rank, then a gap |
| `DENSE_RANK()` | $1+\#\{\text{distinct values}>v_i\}$ | same rank, no gap |

`NTILE(k)` splits the partition into $k$ groups of nearly equal size.

Without `ORDER BY` inside `OVER`, the numbers of `ROW_NUMBER()` have no meaning. With ties, add a unique column to make the numbering repeatable.

### Other rows and running totals
| Function | Returns |
|---|---|
| `LAG(x)`, `LEAD(x)` | the value of the previous or next row |
| `FIRST_VALUE(x)`, `LAST_VALUE(x)` | first and last of the frame |
| `SUM(x) OVER (...)`, `AVG`, `COUNT`, ... | aggregate over the window |

`x - LAG(x) OVER (ORDER BY date)` is the change since the previous row. This is the first difference used in time series. <!-- ADDED: canonical, not in source notes -->

### Frames
With `ORDER BY`, the default frame goes from the start of the partition to the current row **and its ties** (`RANGE UNBOUNDED PRECEDING`). Two consequences:
- `SUM(x) OVER (ORDER BY d)` is a running total. Rows with the same `d` all show the total that includes the whole tie. Use `ROWS UNBOUNDED PRECEDING` to add row by row.
- `LAST_VALUE(x)` returns the current row's value, not the last of the partition. Extend the frame to `UNBOUNDED FOLLOWING`.

A moving average of 7 rows is `AVG(x) OVER (ORDER BY d ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)`.

### Place in the query
Window functions are evaluated after `HAVING`, in the `SELECT` step. They cannot appear in `WHERE`, so filtering by a rank needs a derived table or a [[Common Table Expression]].

## Examples
**Ties.** Employee 11839 signed two contracts of 89,814:
```sql
SELECT salary, from_date,
       ROW_NUMBER() OVER w AS rn,
       RANK()       OVER w AS rk,
       DENSE_RANK() OVER w AS dr
FROM salaries WHERE emp_no = 11839
WINDOW w AS (ORDER BY salary DESC);
```

| salary | from_date | rn | rk | dr |
|---|---|---|---|---|
| 95,810 | 2001-12-11 | 1 | 1 | 1 |
| 93,590 | 2000-12-11 | 2 | 2 | 2 |
| 89,814 | 1997-12-12 | 3 | 3 | 3 |
| 89,814 | 1999-12-12 | 4 | 3 | 3 |
| 89,755 | 1998-12-12 | 5 | 5 | 4 |
| 85,488 | 1996-12-12 | 6 | 6 | 5 |

**Top one per group.** The best-paid current employee of each department:
```sql
WITH ranked AS (
    SELECT d.dept_name, de.emp_no, s.salary,
           ROW_NUMBER() OVER (PARTITION BY de.dept_no
                              ORDER BY s.salary DESC, de.emp_no) AS rn
    FROM dept_emp de
    JOIN departments d ON d.dept_no = de.dept_no
    JOIN salaries s    ON s.emp_no = de.emp_no AND s.to_date = '9999-01-01'
    WHERE de.to_date = '9999-01-01'
)
SELECT dept_name, emp_no, salary FROM ranked WHERE rn = 1 ORDER BY salary DESC;
```
Sales comes first with 158,220. `MAX(salary)` with `GROUP BY` would give the amount but not the person. Use `RANK()` to keep everyone tied for first.

**Managers ranked inside their department.** The course assignment asks for the ranking of the managers' contracts by salary while keeping the count of contracts visible. The function is `ROW_NUMBER()` or `RANK()` with `PARTITION BY dept_no ORDER BY salary DESC`. The join must require that the contract starts within the period as manager.

## See also
[[SQL Aggregate Functions]], [[Common Table Expression]], [[SELECT Statement]], [[SQL Subquery]], [[Moving Average Process]]
