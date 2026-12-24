---
title: "SELECT Statement"
domain: "Computer Science & Data Engineering"
course: "Databases & SQL"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Databases & SQL, Intro & Relational Schemas"
unit: "SQL Queries"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B deck 01-02, Intro & Relational Schemas (SELECT, order of execution); MySQL 8.0 Reference Manual, SELECT"
tags: [databases-sql, sql, queries]
---
## Definition
`SELECT` is the [[SQL]] statement that reads data. It takes one or more tables and returns a table. Its clauses are always written in this order:

```sql
SELECT   columns or expressions
FROM     table
JOIN     other_table ON condition
WHERE    condition on rows
GROUP BY columns
HAVING   condition on groups
ORDER BY columns
LIMIT    number;
```
Only `SELECT` is mandatory. `SELECT *` returns all the columns, which is convenient for exploring but fragile in saved code.

## Properties
### Logical order of execution
The order of evaluation is not the written order:

| Step | Clause | Produces |
|---|---|---|
| 1 | `FROM`, `JOIN` | all combined rows |
| 2 | `WHERE` | rows that pass |
| 3 | `GROUP BY` | groups |
| 4 | `HAVING` | groups that pass |
| 5 | `SELECT` | expressions, [[SQL Window Functions]], aliases |
| 6 | `DISTINCT` | rows without repetition |
| 7 | `ORDER BY` | sorted rows |
| 8 | `LIMIT` | the first rows |

This explains several rules:
- An alias defined in `SELECT` cannot be used in `WHERE`, because it does not exist yet. It can be used in `ORDER BY`.
- `WHERE` cannot contain an aggregate, since the groups come later. That is the role of `HAVING` (see [[SQL Aggregate Functions]]).
- A window function cannot be filtered in `WHERE`. It needs a [[SQL Subquery]] or a [[Common Table Expression]].

MySQL also accepts `SELECT` aliases in `GROUP BY` and `HAVING`. This is an extension that other systems may reject.

The order is logical, not physical. The optimiser may run the steps differently as long as the result is the same.

### Conditions
| Operator | Meaning |
|---|---|
| `=`, `<>`, `<`, `<=`, `>`, `>=` | comparison |
| `BETWEEN a AND b` | $a\le x\le b$, **both ends included** |
| `IN (…)` | equal to one of a list |
| `LIKE 'Mar%'` | pattern: `%` any text, `_` one character |
| `IS NULL`, `IS NOT NULL` | missing or present |
| `AND`, `OR`, `NOT` | `AND` binds tighter than `OR`; use parentheses |

With dates that have a time, `BETWEEN '2024-01-01' AND '2024-01-31'` loses almost all of 31 January, because the end means midnight. The form `>= '2024-01-01' AND < '2024-02-01'` is safer.

### NULL and three-valued logic
`NULL` means "unknown". Any comparison with it gives unknown, even `NULL = NULL`. The connectives extend [[Truth Table|truth tables]] with a third value $U$:

| $p$ | $q$ | $p\wedge q$ | $p\vee q$ |
|---|---|---|---|
| T | U | U | T |
| F | U | F | U |
| U | U | U | U |

and $\neg U=U$. With $F=0$, $U=\tfrac12$, $T=1$, these are $\min$, $\max$ and $1-p$.

`WHERE` keeps a row only if the condition is **true**. So `salary > 50000 OR salary <= 50000` drops the rows with unknown salary, although it looks like a tautology. In two-valued [[Propositional Logic]], $p\vee\neg p$ always holds. Here it does not. <!-- ADDED: canonical, not in source notes -->

### Sorting and limiting
`ORDER BY a DESC, b` sorts by `a` downwards and breaks ties by `b`. Without `ORDER BY`, the order is undefined, so `LIMIT` returns arbitrary rows. With ties on the sorting column, add a unique column to get the same result each time.

## Examples
The first of these fails in MySQL 8.0 with "Unknown column 'yr' in 'where clause'":

```sql
SELECT emp_no, YEAR(hire_date) AS yr FROM employees WHERE yr = 1995;      -- error
SELECT emp_no, YEAR(hire_date) AS yr FROM employees
WHERE hire_date >= '1995-01-01' AND hire_date < '1996-01-01'
ORDER BY hire_date, emp_no
LIMIT 5;
```

## See also
[[SQL]], [[SQL Aggregate Functions]], [[SQL Joins]], [[SQL CASE Expression]], [[SQL Subquery]], [[Truth Table]], [[Missing Data Handling]]
