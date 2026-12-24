---
title: "Common Table Expression"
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
source_ref: "MA3001B deck 05-06, Subqueries, Window Functions & CTEs (CTE); MySQL 8.0 Reference Manual, WITH (Common Table Expressions)"
tags: [databases-sql, sql, queries]
---
## Definition
A **common table expression** (CTE) is a named temporary result defined with `WITH` at the start of a query. It exists only while that query runs.

```sql
WITH name AS (
    SELECT ...
)
SELECT ... FROM name;
```
Several can be listed, separated by commas, and each may use the previous ones.

## Properties
### Compared with the alternatives
| | Lives for | Reusable in the same query | Stored |
|---|---|---|---|
| [[SQL Subquery]] | one place in the query | no | no |
| CTE | one query | yes | no |
| [[SQL View]] | until dropped | yes | the definition |
| Temporary table | the session | yes (in MySQL, not twice in one query) | the rows |

The main benefit is readability: steps are named and read from top to bottom, and not from the inside out.

### Performance
MySQL either merges the CTE into the main query or materialises it once in a temporary table. A CTE used several times is computed once when it is materialised. It is not a performance tool by itself, and it gives the same result as the equivalent subquery. <!-- ADDED: canonical, not in source notes -->

### Recursive CTE
`WITH RECURSIVE` can refer to itself. It has a base query and a recursive one joined by `UNION ALL`:
$$
T_0=\text{base},\qquad T_{i+1}=q(T_i),\qquad T=\bigcup_i T_i,
$$
and it stops when a step adds no rows. This computes reachability in a hierarchy or graph, the same task as [[Breadth First Search]], which plain [[Relational Algebra]] cannot express. If the data contain a cycle, `UNION ALL` does not stop. `UNION` removes repeated rows, and MySQL also limits the depth to 1,000 by default. <!-- ADDED: canonical, not in source notes -->

## Examples
**The course example.** How many contracts signed by women are above the average of all contracts?
```sql
WITH c AS (SELECT AVG(salary) AS avg_salary FROM salaries)
SELECT SUM(CASE WHEN s.salary > c.avg_salary THEN 1 ELSE 0 END) AS above_avg,
       COUNT(*) AS total
FROM salaries s
JOIN employees e ON e.emp_no = s.emp_no AND e.gender = 'F'
CROSS JOIN c;
```
On the full public database the answer is 501,561 of 1,137,726 contracts, 44.1%. The slide shows other figures (171,179 of 387,475, 44.2%), so its copy of the database probably has fewer rows. The CTE has one row, so the `CROSS JOIN` attaches the average to every contract without repeating rows.

**Calendar without gaps.** Years with no data disappear from a `GROUP BY`. Generating them keeps the zeros in a chart:
```sql
WITH RECURSIVE years AS (
    SELECT 1990 AS y
    UNION ALL
    SELECT y + 1 FROM years WHERE y < 2002
)
SELECT y, COUNT(m.emp_no) AS new_managers
FROM years
LEFT JOIN dept_manager m ON YEAR(m.from_date) = y
GROUP BY y;
```

## See also
[[SQL Subquery]], [[SQL View]], [[SQL Window Functions]], [[SQL Aggregate Functions]], [[Breadth First Search]]
