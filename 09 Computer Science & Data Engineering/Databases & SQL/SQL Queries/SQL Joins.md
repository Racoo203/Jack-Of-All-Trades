---
title: "SQL Joins"
domain: "Computer Science & Data Engineering"
course: "Databases & SQL"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Databases & SQL, Joins"
unit: "SQL Queries"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B deck 04, Joins (Trabajando con múltiples tablas); course file tableau_tasks.sql; MySQL 8.0 Reference Manual, JOIN Clause"
tags: [databases-sql, sql, queries, joins]
---
## Definition
A **join** combines rows of two tables into one result according to a condition, usually equality between a [[Foreign Key]] and the key it references. In [[Relational Algebra]], $R\bowtie_\theta S=\sigma_\theta(R\times S)$: conceptually, form all pairs and keep those that satisfy $\theta$.

```sql
SELECT e.first_name, e.last_name, s.salary
FROM employees e
JOIN salaries s ON e.emp_no = s.emp_no;
```
`e` and `s` are aliases. They shorten the query and say which table each column comes from. `JOIN` alone means `INNER JOIN`.

## Properties
### Types
| Join | Rows returned |
|---|---|
| `INNER JOIN` | pairs that match |
| `LEFT JOIN` | the pairs, plus the left rows without a match, with `NULL` on the right |
| `RIGHT JOIN` | the same with the sides exchanged |
| `FULL OUTER JOIN` | the pairs, plus the unmatched rows of both sides |
| `CROSS JOIN` | all $\lvert R\rvert\cdot\lvert S\rvert$ pairs, with no condition |
| self join | a table joined with itself under two aliases |

`A RIGHT JOIN B` equals `B LEFT JOIN A`, so most people write only left joins.

> [!note]
> The slide summary includes `FULL OUTER JOIN`, but MySQL does not implement it. Take the `LEFT JOIN` and add, with `UNION ALL`, the right rows that have no match.

### Rows without a match (anti-join)
Keep the unmatched rows by asking for `NULL` in the key of the right table:
```sql
SELECT e.emp_no
FROM employees e
LEFT JOIN dept_manager m ON m.emp_no = e.emp_no
WHERE m.emp_no IS NULL;              -- the 300,000 who never managed
```

### How many rows come out
If value $k$ appears $a_k$ times in $R$ and $b_k$ times in $S$, the inner join has
$$
\sum_k a_k b_k
$$
rows. The usual picture with two overlapping circles hides this. It shows which keys survive, not how often they are repeated. If the key is unique on one side ($b_k\le1$), no row of $R$ is repeated. If it is unique on neither side, rows multiply.

**The fan-out trap.** Employee 10004 has 16 salary rows and 2 titles. Joining both to the employee gives $16\cdot2=32$ rows, and the sum of the salaries comes out as 1,808,392 instead of 904,196. Remedies: aggregate each table before joining, or join on the dates as well.

### Joining tables with history
Two tables with periods need the condition that the periods agree, not only the person. The course script computes the average salary per department with
```sql
JOIN t_dept_emp de ON de.emp_no = e.emp_no
```
Someone who changed department is then counted in **both** departments for all years. On the public employees database this produces 3,142,095 rows from 2,844,047 contracts. Adding the dates gives 2,843,869:
```sql
JOIN dept_emp de ON de.emp_no = s.emp_no
                AND s.from_date >= de.from_date
                AND s.from_date <  de.to_date
```
The averages change. For Customer Service in 1995, the mean goes from 57,662 to 55,774.

### Condition in ON or in WHERE
In an inner join it makes no difference. In a left join it does:
- in `ON`, the condition decides which right rows match, and every left row stays;
- in `WHERE`, it is applied after the join. A row with `NULL` on the right fails it, so the left join silently becomes an inner join.

### How the DBMS computes it
| Algorithm | Idea | Cost for sizes $n$, $m$ |
|---|---|---|
| nested loop | for each row, scan the other table | $O(nm)$ |
| index nested loop | for each row, look up a [[Database Index]] | $O(n\log m)$ |
| hash join | build a hash table ([[Hashing Tables]]) on the smaller side, probe with the other | $O(n+m)$ expected |
| merge join | walk two sorted inputs | $O(n+m)$ after sorting |

<!-- ADDED: canonical, not in source notes -->

## Examples
**More than two tables.** Each `JOIN` adds one table with its own condition:
```sql
SELECT e.first_name, e.last_name, e.hire_date, m.from_date, d.dept_name
FROM employees e
JOIN dept_manager m ON m.emp_no = e.emp_no
JOIN departments d  ON d.dept_no = m.dept_no;
```

**Is any manager called Markovitch?** A left join from `employees` filtered by last name returns 181 people. Sorted by `dept_no` in descending order, the only one with a department appears first: Margareta Markovitch, employee 110022, manager of d001 since 1985-01-01. The other 180 have `NULL`.

**Average pay of the managers of each department.** `dept_manager` and `salaries` are not adjacent in the diagram, but they share `emp_no`, so they can be joined directly:
```sql
SELECT d.dept_name, ROUND(AVG(s.salary), 2) AS avg_salary
FROM departments d
JOIN dept_manager m ON m.dept_no = d.dept_no
JOIN salaries s     ON s.emp_no  = m.emp_no
GROUP BY d.dept_no;
```
Marketing has the highest, 88,371.69. This averages all the contracts of those people, including those from before they were managers.

## See also
[[Foreign Key]], [[Relational Algebra]], [[SQL Aggregate Functions]], [[SQL Subquery]], [[SELECT Statement]], [[Pandas DataFrames]]
