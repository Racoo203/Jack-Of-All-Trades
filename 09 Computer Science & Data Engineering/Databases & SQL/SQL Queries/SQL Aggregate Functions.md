---
title: "SQL Aggregate Functions"
domain: "Computer Science & Data Engineering"
course: "Databases & SQL"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Databases & SQL, SQL Aggregate Functions"
unit: "SQL Queries"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B module page (aggregate functions); course file tableau_tasks.sql; MySQL 8.0 Reference Manual, Aggregate Functions"
tags: [databases-sql, sql, queries]
---
## Definition
An **aggregate function** takes a set of rows and returns one value. `GROUP BY` splits the rows into groups with equal values and applies the function to each group, so the result has **one row per group**. Without `GROUP BY`, the whole table is one group.

| Function | Returns |
|---|---|
| `COUNT(*)` | number of rows |
| `COUNT(x)` | number of rows where `x` is not `NULL` |
| `COUNT(DISTINCT x)` | number of different non-null values |
| `SUM(x)`, `AVG(x)` | total and mean of the non-null values |
| `MIN(x)`, `MAX(x)` | smallest and largest |

## Properties
### WHERE and HAVING
| | Filters | When | Aggregates allowed |
|---|---|---|---|
| `WHERE` | rows | before grouping | no |
| `HAVING` | groups | after grouping | yes |

A condition on a plain column belongs in `WHERE`: fewer rows are grouped, and an index can be used. The course script filters with `HAVING calendar_year <= 2002`. This gives the same result as a `WHERE` on the date, because the year is one of the grouping columns, but it groups the discarded years first.

### NULLs
- All aggregates except `COUNT(*)` ignore `NULL`. `AVG(x)` divides by the number of known values, which is not the average with missing values as 0.
- `SUM` of no rows is `NULL`, and `COUNT` of no rows is 0. Use `COALESCE(SUM(x), 0)` when a total of zero is meant.
- `GROUP BY` puts all the `NULL`s in one group.

### Every selected column must be determined by the group
With `GROUP BY dept_no`, selecting `first_name` has no meaning: which of the names? MySQL 8.0 rejects it by default (`ONLY_FULL_GROUP_BY`), with error 1140 or 1055. Each selected column must be grouped, inside an aggregate, or functionally dependent on the grouping columns (see [[Database Normalization]]). Grouping by `d.dept_no` allows selecting `d.dept_name`, since the first is the key.

To get the *row* that has the maximum, and not only its value, use [[SQL Window Functions]].

### Averages do not combine
The mean of group means equals the overall mean only when each is weighted by its size:
$$
\bar x=\frac{\sum_g n_g\bar x_g}{\sum_g n_g}\neq\frac1G\sum_g\bar x_g\quad\text{in general.}
$$
A dashboard that averages a column of averages makes this error. Sums and counts do combine, so export those and divide at the end. <!-- ADDED: canonical, not in source notes -->

### Joins multiply rows
If an aggregate follows a join that repeats rows, the repeated values are summed again. [[SQL Joins]] shows a salary total that doubles this way. Aggregate first and join after.

### Subtotals
`GROUP BY a WITH ROLLUP` adds a row with the total, marked by `NULL` in `a`.

## Examples
Employees by gender, and staff whose average contract is above 140,000:

```sql
SELECT gender, COUNT(*) AS n FROM employees GROUP BY gender;

SELECT emp_no, ROUND(AVG(salary), 2) AS avg_salary
FROM salaries
WHERE from_date >= '1985-01-01'      -- rows
GROUP BY emp_no
HAVING AVG(salary) > 140000          -- groups
ORDER BY avg_salary DESC;
```
The first returns 179,973 men and 120,051 women. The second returns two people: 109334 with 141,835.33 and 205000 with 141,064.64.

**Rows are not people.** `SELECT COUNT(*), COUNT(DISTINCT emp_no) FROM salaries` gives 2,844,047 contracts and 300,024 employees. "Average salary" over this table is an average over contracts, 63,810.74, which weights long careers more.

## See also
[[SELECT Statement]], [[SQL Window Functions]], [[SQL Joins]], [[SQL CASE Expression]], [[Pandas DataFrames]], [[Missing Data Handling]]
