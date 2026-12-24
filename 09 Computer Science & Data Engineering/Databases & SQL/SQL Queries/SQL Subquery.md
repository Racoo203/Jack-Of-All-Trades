---
title: "SQL Subquery"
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
source_ref: "MA3001B deck 05-06, Subqueries, Window Functions & CTEs; MySQL 8.0 Reference Manual, Subqueries"
tags: [databases-sql, sql, queries, subqueries]
---
## Definition
A **subquery** is a `SELECT` written inside another statement, in parentheses. The outer query uses its result as a value, a list or a table.

| Returns | Used as | Example of use |
|---|---|---|
| one value (scalar) | a number or text | `salary > (SELECT AVG(salary) ...)` |
| one column | a list | `emp_no IN (SELECT ...)` |
| a table (derived table) | a source | `FROM (SELECT ...) AS t` |
| existence only | a condition | `EXISTS (SELECT ...)` |

In MySQL a derived table must have an alias.

## Properties
### Correlated and uncorrelated
An **uncorrelated** subquery does not mention the outer query and can be evaluated once. A **correlated** subquery uses a column of the outer row, so logically it is evaluated again for each row. The optimiser often turns it into a join, but not always.

### IN, EXISTS and JOIN
`IN` and `EXISTS` ask whether a match exists. They return each outer row at most once, which is the **semijoin** of [[Relational Algebra]]. An inner join repeats the outer row for each match. To list customers who have bought something, `EXISTS` is right, and a join needs `DISTINCT`.

### The NOT IN trap
`x NOT IN (a, b, NULL)` means $x\ne a\wedge x\ne b\wedge x\ne\text{NULL}$. The last term is unknown, so the whole condition is false or unknown and **never true**. If the subquery returns a single `NULL`, `NOT IN` returns no rows. `NOT EXISTS` does not have this problem, since it only asks whether a row was found. <!-- ADDED: canonical, not in source notes -->

### A scalar subquery must return one row
If it returns more, the statement fails with "Subquery returns more than 1 row". If it returns none, the value is `NULL`.

### Alternatives
A subquery that is long or used twice reads better as a [[Common Table Expression]]. If other queries need it too, store it as a [[SQL View]].

## Examples
**With IN.** Names of all managers:
```sql
SELECT e.first_name, e.last_name
FROM employees e
WHERE e.emp_no IN (SELECT m.emp_no FROM dept_manager m);     -- 24 rows
```

**Exercise of the course.** All the information of the managers hired between 1 January 1990 and 1 January 1995:
```sql
SELECT *
FROM employees e
WHERE e.hire_date BETWEEN '1990-01-01' AND '1995-01-01'
  AND EXISTS (SELECT 1 FROM dept_manager m WHERE m.emp_no = e.emp_no);   -- 2 rows
```

**NOT IN and NULL.** Three customers exist (Ana, Luis, Eva), and one sale has no customer recorded. Who has bought nothing?
```sql
SELECT name FROM customers
WHERE customer_id NOT IN (SELECT customer_id FROM sales);                 -- no rows
SELECT name FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM sales s WHERE s.customer_id = c.customer_id);  -- Eva
```

**Correlated.** Contracts above that employee's own average:
```sql
SELECT s.emp_no, s.from_date, s.salary
FROM salaries s
WHERE s.emp_no = 10001
  AND s.salary > (SELECT AVG(x.salary) FROM salaries x WHERE x.emp_no = s.emp_no);   -- 9 rows
```

## See also
[[SELECT Statement]], [[Common Table Expression]], [[SQL Joins]], [[SQL View]], [[Quantifiers]]
