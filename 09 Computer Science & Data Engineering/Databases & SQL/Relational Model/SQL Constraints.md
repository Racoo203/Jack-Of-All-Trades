---
title: "SQL Constraints"
domain: "Computer Science & Data Engineering"
course: "Databases & SQL"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Databases & SQL, Intro & Relational Schemas"
unit: "Relational Model"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B deck 01-02, Intro & Relational Schemas (constraints); MySQL 8.0 Reference Manual, CREATE TABLE"
tags: [databases-sql, integrity]
---
## Definition
A **constraint** is a rule declared on a table that every row must satisfy. The DBMS checks it on each insert, update or delete and rejects the statement if the rule breaks. The data stay valid whichever program writes them.

## Properties
### The constraints
| Constraint | Rule |
|---|---|
| `NOT NULL` | the column must have a value |
| `UNIQUE` | no two rows share the value; several `NULL`s are allowed in MySQL |
| `PRIMARY KEY` | `UNIQUE` and `NOT NULL`, one per table ([[Primary Key]]) |
| `FOREIGN KEY` | the value exists in the parent table ([[Foreign Key]]) |
| `CHECK` | a condition on the row is not false |
| `DEFAULT` | value used when the insert omits the column |

`DEFAULT` does not reject anything, so strictly it is a column property. The course lists it with the others.

### NOT NULL and DEFAULT are different
- `NOT NULL` without a default: leaving the column out is an error in strict mode.
- `DEFAULT 0` without `NOT NULL`: leaving it out stores 0, but writing `NULL` explicitly stores `NULL`.
- Together they guarantee a value. A counter such as `complaints INT NOT NULL DEFAULT 0` needs both.

### CHECK and NULL
A `CHECK` fails only when the condition is **false**. With `NULL` the condition is unknown, so the row passes: `CHECK (age >= 18)` accepts an unknown age. This is the opposite of `WHERE`, which keeps only rows where the condition is true.

> [!note]
> MySQL versions before 8.0.16 accepted the `CHECK` syntax and ignored it.

### Adding a constraint later
`ALTER TABLE ... ADD CONSTRAINT` first validates the existing rows and fails if any breaks the rule. Naming constraints makes error messages readable and allows them to be dropped by name. <!-- ADDED: canonical, not in source notes -->

### Constraint or application code
A check in the application gives a friendlier message. It does not protect against another program, a manual edit or two simultaneous requests that both see the value as free. Rules that must always hold belong in the database.

## Examples
```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name        VARCHAR(40) NOT NULL,
    email       VARCHAR(60) UNIQUE,
    complaints  INT NOT NULL DEFAULT 0,
    CONSTRAINT chk_complaints CHECK (complaints >= 0)
);
```

| Insert | Result in MySQL 8.0 |
|---|---|
| (1, 'Ana', 'a@x'), complaints omitted | accepted, complaints = 0 |
| second row with 'a@x' | error 1062, duplicate entry |
| name = `NULL` | error 1048, column cannot be null |
| complaints = −1 | error 3819, check constraint violated |
| two rows without email | accepted |

To read the rules of an unknown table, run `SHOW CREATE TABLE employees;`, which prints its definition.

## See also
[[Primary Key]], [[Foreign Key]], [[SQL Data Types]], [[SQL]], [[Database Transaction]]
