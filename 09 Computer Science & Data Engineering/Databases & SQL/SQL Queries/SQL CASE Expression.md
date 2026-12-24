---
title: "SQL CASE Expression"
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
source_ref: "MA3001B deck 05-06, Subqueries, Window Functions & CTEs (CASE); course file tableau_tasks.sql; MySQL 8.0 Reference Manual, Flow Control Functions"
tags: [databases-sql, sql, queries]
---
## Definition
`CASE` returns a value that depends on conditions. It is the if-then-else of [[SQL]].

```sql
CASE
    WHEN condition_1 THEN value_1
    WHEN condition_2 THEN value_2
    ELSE value_3
END AS column_name
```
The conditions are tested in order, and the **first** true one decides. Without `ELSE`, the result is `NULL` when none is true. The course calls it the CASE statement. Inside a query it is an **expression**, so it can go anywhere a value can: `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY` or inside an aggregate.

## Properties
### Simple form
`CASE gender WHEN 'M' THEN 'Male' WHEN 'F' THEN 'Female' END` compares one expression with fixed values. It uses `=`, so `WHEN NULL` never matches. Test for `NULL` with the general form and `IS NULL`.

### Order matters
Since the first match wins, ranges can be written without repeating limits: after `WHEN x > 30000`, the next `WHEN x >= 20000` already means $20000\le x\le30000$. Written in the opposite order, the second branch would never be reached.

### Conditional aggregation
Placing `CASE` inside an aggregate counts or sums only some rows, and several columns can be computed in one pass:
$$
\texttt{SUM(CASE WHEN }c\texttt{ THEN 1 ELSE 0 END)}=\#\{\text{rows where }c\}.
$$
With `AVG` it gives a proportion. This also turns rows into columns (a pivot).

> [!warning]
> `COUNT(CASE WHEN c THEN 1 ELSE 0 END)` counts **all** rows, because 0 is not `NULL`. Use `SUM`, or `COUNT` without the `ELSE`.

### Types
All branches should return the same type. Mixing numbers and text converts the numbers to text, and they then sort as text.

## Examples
**Manager or employee.** Combined with a left join:
```sql
SELECT e.emp_no, e.first_name, e.last_name,
       CASE WHEN m.emp_no IS NOT NULL THEN 'Manager' ELSE 'Employee' END AS role
FROM employees e
LEFT JOIN dept_manager m ON m.emp_no = e.emp_no;
```

**Salary growth of the managers**, as the difference between the largest and smallest contract:
```sql
SELECT m.emp_no,
       MAX(s.salary) - MIN(s.salary) AS growth,
       CASE
           WHEN MAX(s.salary) - MIN(s.salary) > 30000  THEN 'more than 30,000'
           WHEN MAX(s.salary) - MIN(s.salary) >= 20000 THEN '20,000 to 30,000'
           ELSE 'less than 20,000'
       END AS band
FROM dept_manager m
JOIN salaries s ON s.emp_no = m.emp_no
GROUP BY m.emp_no;
```
Employee 110022 grew 37,241 (first band) and 110085 grew 28,417 (second). The maximum minus the minimum equals the raise only if the salary never fell. The last contract minus the first is the exact definition.

**Active flag per year.** The course script crosses every calendar year with every manager and marks the years in the job:
```sql
CASE WHEN YEAR(m.to_date) >= y.calendar_year
      AND YEAR(m.from_date) <= y.calendar_year THEN 1 ELSE 0 END AS active
```
The `CROSS JOIN` is needed to get rows for the years with zero.

## See also
[[SELECT Statement]], [[SQL Aggregate Functions]], [[SQL Joins]], [[Tableau]], [[Categorical Encoding]]
