---
title: "SQL User-Defined Function"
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
source_ref: "MA3001B deck 07, Views & Stored Routines (functions); MySQL 8.0 Reference Manual, CREATE FUNCTION and Restrictions on Stored Programs"
tags: [databases-sql, sql, database-programming, stored-routines]
---
## Definition
A **user-defined function** is a stored routine that returns **exactly one value** and is used inside an expression, like `ROUND` or `YEAR`.

```sql
DELIMITER $$
CREATE FUNCTION function_name (p_input INT) RETURNS DECIMAL(10,2)
READS SQL DATA
BEGIN
    DECLARE v_result DECIMAL(10,2);
    SELECT ... INTO v_result ... ;
    RETURN v_result;
END$$
DELIMITER ;

SELECT function_name(10001);
```

## Properties
### Function or procedure
| | Function | [[Stored Procedure]] |
|---|---|---|
| Run with | `SELECT f(x)`, inside any expression | `CALL p(x)` |
| Returns | one value, with `RETURN` | nothing, or any number of `OUT` values and result sets |
| Parameters | input only | `IN`, `OUT`, `INOUT` |
| Inside a `SELECT` | yes | no |
| `COMMIT` or `ROLLBACK` inside | no | yes |

Use a function to compute a value and a procedure to perform an action.

### Can a function change data?
The course's rule is to use a procedure whenever there is an `INSERT`, `UPDATE` or `DELETE`. That is good practice, because a `SELECT` that changes data surprises everyone. It is not a hard limit in MySQL.
<!-- CORRECTED: the slide says a function cannot be used when an INSERT, UPDATE or DELETE is needed; MySQL 8.0 accepts them inside a function declared MODIFIES SQL DATA, as tested. The real limit is that it cannot modify a table that the calling statement is already using (error 1442) -->
SQL Server does forbid it.

### Declared characteristics
With binary logging on, which is the default in MySQL 8.0, the definition must include one of these, or it fails with error 1418:
- `DETERMINISTIC`: the same input always gives the same result;
- `NO SQL`: it contains no SQL statements;
- `READS SQL DATA`: it only reads.

MySQL trusts the declaration and does not check it. A false `DETERMINISTIC` can give wrong results. <!-- ADDED: canonical, not in source notes -->

### Cost
A function that runs a query is executed **once per row** of the calling `SELECT`. Over a million rows that is a million small queries, where a join with `GROUP BY` would do it in one pass. In `WHERE`, applying a function to a column also disables its index ([[Database Index]]).

## Examples
```sql
DELIMITER $$
CREATE FUNCTION f_emp_avg_salary (p_emp_no INT) RETURNS DECIMAL(10,2)
READS SQL DATA
BEGIN
    DECLARE v_avg DECIMAL(10,2);
    SELECT AVG(salary) INTO v_avg FROM salaries WHERE emp_no = p_emp_no;
    RETURN v_avg;
END$$
DELIMITER ;

SELECT emp_no, first_name, f_emp_avg_salary(emp_no) AS avg_salary
FROM employees
WHERE emp_no IN (10001, 10002, 10003);
```

| emp_no | first_name | avg_salary |
|---|---|---|
| 10001 | Georgi | 75,388.94 |
| 10002 | Bezalel | 68,854.50 |
| 10003 | Parto | 43,030.29 |

**The course exercise.** Given a first and last name, return the salary of the latest contract. The hint uses two variables: first store `MAX(from_date)`, then select the salary at that date. One query does the same: `ORDER BY from_date DESC LIMIT 1`. Homonyms make the answer ambiguous, so the employee number is the better input.

## See also
[[Stored Procedure]], [[SQL View]], [[SQL Aggregate Functions]], [[SQL]]
