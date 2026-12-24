---
title: "SQL"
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
source_ref: "MA3001B deck 01-02, Intro & Relational Schemas; ISO/IEC 9075 (SQL standard); MySQL 8.0 Reference Manual"
tags: [databases-sql, sql]
---
## Definition
**SQL** (Structured Query Language) is the standard language for defining, changing and querying data in a [[Relational Database]]. It is **declarative**: a statement describes the result, and the DBMS decides how to compute it.

A **query** is a statement that asks for data. Every DBMS implements the same core with its own extensions, called a **dialect**. The examples in these notes run on MySQL 8.0.

## Properties
### Sublanguages
| Group | Purpose | Statements |
|---|---|---|
| DDL, definition | create and change structures | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML, manipulation | change rows | `INSERT`, `UPDATE`, `DELETE` |
| DQL, query | read rows | `SELECT` |
| DCL, control | permissions | `GRANT`, `REVOKE` |
| TCL, transactions | group changes | `START TRANSACTION`, `COMMIT`, `ROLLBACK` |

Some authors count `SELECT` as part of DML.

### CRUD
The four basic operations of any data application map to one statement each.

| Operation | Statement |
|---|---|
| Create | `INSERT` |
| Read | `SELECT` |
| Update | `UPDATE` |
| Delete | `DELETE` |

"Create" here means a row. `CREATE TABLE` belongs to the design of the database.

### DELETE, TRUNCATE and DROP
| | Removes | `WHERE` | Can be rolled back in MySQL |
|---|---|---|---|
| `DELETE` | chosen rows | yes | yes |
| `TRUNCATE` | all rows, resets the counter | no | no |
| `DROP TABLE` | rows and the table itself | no | no |

> [!warning]
> `UPDATE` or `DELETE` without `WHERE` affects **every** row. Run a `SELECT` with the same condition first, and make the change inside a [[Database Transaction]].

### Syntax rules
- Statements end with `;`. Comments start with `-- ` or go between `/*` and `*/`.
- Keywords ignore case, and indentation is free. Capital keywords are a convention.
- Text goes in single quotes. In standard SQL, double quotes are for names; MySQL uses backticks for names.
- Name the columns in `INSERT`. Without them the values must follow the table's exact column order, and the statement breaks when a column is added.

### Dialect differences
| Task | MySQL | PostgreSQL | SQL Server |
|---|---|---|---|
| first 10 rows | `LIMIT 10` | `LIMIT 10` | `TOP 10` |
| automatic number | `AUTO_INCREMENT` | `GENERATED AS IDENTITY` | `IDENTITY` |
| join text | `CONCAT(a, b)` | `a \|\| b` | `a + b` |
| full outer join | not available | yes | yes |

<!-- ADDED: canonical, not in source notes -->

### SQL injection
Building a query by joining strings with user input lets the input change the query. With `' OR '1'='1` typed as a password, the condition becomes always true. The defence is a **parameterised query**, where the driver sends the values separately from the text. <!-- ADDED: canonical, not in source notes -->

## Examples
```sql
INSERT INTO departments (dept_no, dept_name) VALUES ('d010', 'Data Science');
SELECT dept_name FROM departments WHERE dept_no = 'd010';
UPDATE departments SET dept_name = 'Analytics' WHERE dept_no = 'd010';
DELETE FROM departments WHERE dept_no = 'd010';
```

From Python, with a parameter instead of string formatting:
```python
cur.execute("SELECT * FROM employees WHERE last_name = %s", (name,))
```

## See also
[[Relational Database]], [[SELECT Statement]], [[SQL Joins]], [[SQL Constraints]], [[Relational Algebra]], [[Pandas DataFrames]]
