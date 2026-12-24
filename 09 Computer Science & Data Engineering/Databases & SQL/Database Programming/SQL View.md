---
title: "SQL View"
domain: "Computer Science & Data Engineering"
course: "Databases & SQL"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Databases & SQL, Views & Stored Routines"
unit: "Database Programming"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B deck 07, Views & Stored Routines; MySQL 8.0 Reference Manual, Updatable and Insertable Views"
tags: [databases-sql, sql, database-programming]
---
## Definition
A **view** is a virtual table defined by a stored `SELECT`. It has no rows of its own: each time it is used, the DBMS runs its query on the **base tables**.

```sql
CREATE OR REPLACE VIEW view_name AS
SELECT ... ;
SELECT * FROM view_name;
DROP VIEW IF EXISTS view_name;
```

## Properties
### What it is for
- **Reuse:** many users need the same query, and it is written once.
- **Security:** a user can be allowed to read the view and not the tables, so salaries or emails stay hidden.
- **A stable interface:** the tables can be reorganised while the view keeps the old column names.

### Always current
Since only the query is stored, a view takes almost no space and reflects any change in the data immediately. It also does not make anything faster, because the query runs every time.

A new **column** in a base table does not appear in an existing view, even if the view was written with `SELECT *`. MySQL expands the list of columns when the view is created. <!-- ADDED: canonical, not in source notes -->

### Can data be changed through a view?
Sometimes. A view is **updatable** when each of its rows corresponds to exactly one row of a base table. It is not updatable if it uses an aggregate, a window function, `DISTINCT`, `GROUP BY`, `HAVING` or `UNION`.
<!-- CORRECTED: the slide says that rows cannot be inserted or updated through a view because it is not a real table; changed because MySQL allows it for simple views, checked on MySQL 8.0 -->

For an insert, the view must also include every base column that has no default. `WITH CHECK OPTION` rejects changes that would make the row leave the view.

### View, CTE and materialised view
A [[Common Table Expression]] is a view for a single query. A **materialised view** stores the rows and must be refreshed, so it is fast and possibly out of date. PostgreSQL and Oracle have them. MySQL does not, and a table refreshed on a schedule takes their place. <!-- ADDED: canonical, not in source notes -->

> [!warning]
> Views built on views hide large joins behind a short query. Look at the plan with `EXPLAIN` when one is slow.

## Examples
**Latest assignment per employee.** Some employees appear twice in `dept_emp`:
```sql
CREATE OR REPLACE VIEW v_dept_emp_latest AS
SELECT emp_no, MAX(from_date) AS from_date, MAX(to_date) AS to_date
FROM dept_emp
GROUP BY emp_no;
```
Employee 10010 was in d004 from 1996-11-24 to 2000-06-26 and has been in d006 since then. The view shows the single period from 2000-06-26 to 9999-01-01. Taking the two maxima separately is right only if the assignment that started last also ends last.

**Average salary of the managers.** On the public database this returns 66,924.27:
```sql
CREATE OR REPLACE VIEW v_manager_avg_salary AS
SELECT ROUND(AVG(s.salary), 2) AS avg_salary
FROM salaries s
JOIN dept_manager m ON m.emp_no = s.emp_no;
```

**Updating.** Tested in MySQL 8.0:

| Statement | Result |
|---|---|
| `UPDATE` on a view with two columns of `customers` | the table changes |
| `UPDATE` on a view with `SUM` and `GROUP BY` | error 1288, not updatable |
| set amount = 10 through a view `WHERE amount >= 50 WITH CHECK OPTION` | error 1369, check option failed |

## See also
[[SELECT Statement]], [[Common Table Expression]], [[SQL Subquery]], [[Stored Procedure]], [[Relational Database]], [[Access Control]]
