---
title: "Primary Key"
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
source_ref: "MA3001B deck 01-02, Intro & Relational Schemas (keys); Silberschatz, Korth & Sudarshan, Database System Concepts, ch. 2"
tags: [databases-sql, keys, relational-model]
---
## Definition
A **primary key** is the column, or the set of columns, chosen to identify each row of a table. Its values are **unique** and never `NULL`. A table has at most one primary key.

Let $R$ be a relation with attribute set $A$.
- $K\subseteq A$ is a **superkey** if no two distinct rows can agree on all of $K$.
- A **candidate key** is a minimal superkey: removing any attribute breaks uniqueness.
- The **primary key** is the candidate key the designer picks. The others are **alternate keys**, declared with `UNIQUE`.

"Can agree" refers to every valid state of the table, so a key is a statement about the business rules and not about the current rows.

## Properties
### Primary and unique keys
| | Primary key | Unique key |
|---|---|---|
| `NULL` allowed | no | yes |
| Number per table | 1 | 0, 1, 2, ... |
| Columns per key | one or more | one or more |

In MySQL a unique column accepts **several** `NULL`s, since `NULL` is not equal to `NULL` (see the logic in [[SELECT Statement]]). SQL Server accepts only one by default.

### A composite key is one key
In `dept_emp` the primary key is the pair (`emp_no`, `dept_no`). The table has one key made of two columns, not two keys. Each column may repeat alone, but the pair may not. This encodes a rule: an employee can be recorded **once** per department. Someone who leaves a department and later returns could not be stored. In `salaries` the key is (`emp_no`, `from_date`), because the same person has many contracts.

### Is this column a key?
The course asks whether a company's phone number could be a primary key. Test each candidate:
1. **Unique** for every row there will ever be? Two companies should not share a phone number, but two companies in different states can share a name.
2. **Always known?** A company may not have a phone, so the column needs `NULL`. That rules it out as a primary key, though it can be a unique key.
3. **Stable?** Phone numbers change, and every reference would have to change too.

### Natural and surrogate keys
A **natural key** has meaning outside the database, such as a tax number. A **surrogate key** is a generated number (`AUTO_INCREMENT` in MySQL). <!-- ADDED: canonical, not in source notes -->
- The surrogate is small, stable and never `NULL`.
- It does not prevent duplicates of the real entity. The natural key still needs a `UNIQUE` constraint, or the same customer can be registered twice with two ids.

### Physical effect
Declaring the key creates a [[Database Index]]. In MySQL's InnoDB engine the rows themselves are stored in primary-key order (a clustered index), and every other index stores a copy of the primary key. Short keys keep all indexes small.

## Examples
```sql
CREATE TABLE companies (
    company_id INT AUTO_INCREMENT,
    name       VARCHAR(80) NOT NULL,
    phone      VARCHAR(20),
    PRIMARY KEY (company_id),
    UNIQUE KEY (phone)
);
```
Two rows with `phone = NULL` are accepted. Two rows with the same number are rejected with error 1062, duplicate entry.

A key in the data is a hypothesis to test. This query returns rows only if the claim is false:
```sql
SELECT first_name, last_name, COUNT(*) AS n
FROM employees
GROUP BY first_name, last_name
HAVING COUNT(*) > 1;
```
In the employees database it returns 19,683 repeated names, up to 5 people each, so the full name is not a key.

## See also
[[Foreign Key]], [[SQL Constraints]], [[Database Normalization]], [[Relational Database]], [[Database Index]]
