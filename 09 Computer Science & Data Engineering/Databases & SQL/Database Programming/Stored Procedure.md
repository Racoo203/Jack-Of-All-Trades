---
title: "Stored Procedure"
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
source_ref: "MA3001B deck 07, Views & Stored Routines; course file tableau_tasks.sql; MySQL 8.0 Reference Manual, CREATE PROCEDURE"
tags: [databases-sql, sql, database-programming, stored-routines]
---
## Definition
A **stored routine** is a named block of SQL kept in the database and run on request. There are two kinds: the **stored procedure**, run with `CALL`, and the [[SQL User-Defined Function]], used inside expressions.

```sql
DELIMITER $$
CREATE PROCEDURE procedure_name (IN p_input INT, OUT p_output DECIMAL(10,2))
BEGIN
    -- statements ending in ;
END$$
DELIMITER ;

CALL procedure_name(10001, @result);
```

## Properties
### Why DELIMITER
The client sends a statement when it finds `;`. The body of a procedure contains several, so the client would cut it at the first. `DELIMITER $$` changes the end mark while the procedure is defined, and `DELIMITER ;` restores it. It is a command of the client (Workbench, `mysql`) and not part of SQL.

### Parameters
| Mode | Direction | Typical use |
|---|---|---|
| `IN` (default) | from the caller to the procedure | filters |
| `OUT` | from the procedure to the caller | a computed value |
| `INOUT` | both | a value that is modified |

An `OUT` parameter is filled with `SELECT ... INTO p_output`. The caller passes a session variable, whose name starts with `@`, and reads it afterwards. `SELECT ... INTO` fails if the query returns more than one row.

A parameter with the same name as a column hides the column: `WHERE emp_no = emp_no` is true for every row. The prefix `p_` for parameters and `v_` for local variables avoids it.

### What a procedure can do
It can declare variables (`DECLARE`), use `IF`, `WHILE` and cursors, handle errors, manage a [[Database Transaction]], change data and return one or several result sets.

### When to use one
| In favour | Against |
|---|---|
| one definition for all applications | logic is split between the database and the code |
| fewer trips over the network | harder to test, debug and version |
| permission to run it without access to the tables | syntax differs between systems, so it is hard to migrate |

## Examples
**OUT parameter.** Average salary of one employee:
```sql
DELIMITER $$
CREATE PROCEDURE emp_avg_salary (IN p_emp_no INT, OUT p_avg DECIMAL(10,2))
BEGIN
    SELECT AVG(salary) INTO p_avg
    FROM salaries
    WHERE emp_no = p_emp_no;
END$$
DELIMITER ;

CALL emp_avg_salary(11300, @avg);
SELECT @avg;                          -- 48193.80
```

**Mixing a name with an average.** Selecting `first_name` and `AVG(salary)` without `GROUP BY` gives error 1140, as the slides show. Add `GROUP BY e.emp_no`; the name is allowed because it depends on the key (see [[SQL Aggregate Functions]]).

**Search by name.** A course exercise asks for `emp_info`, which receives a first and last name and returns the employee number in an `OUT` parameter. In the public database 19,683 names are repeated, and for those `SELECT ... INTO` stops with error 1172, "Result consisted of more than one row". A name is not a key ([[Primary Key]]). Adding `LIMIT 1` avoids the error but picks someone arbitrarily.

**A report with a range.** The course's fourth task creates `filter_salary` with two limits and returns the average salary by gender and department for contracts between them. It returns a result set and needs no `OUT`. Its parameters are `FLOAT`; `DECIMAL(10,2)` is better for money ([[SQL Data Types]]).

## See also
[[SQL User-Defined Function]], [[SQL View]], [[Database Transaction]], [[SQL]], [[Tableau]]
