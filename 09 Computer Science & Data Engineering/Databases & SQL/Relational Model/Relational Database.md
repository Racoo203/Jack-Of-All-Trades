---
title: "Relational Database"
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
source_ref: "MA3001B deck 01-02, Intro & Relational Schemas; Codd, A Relational Model of Data for Large Shared Data Banks, CACM 13(6), 1970; Silberschatz, Korth & Sudarshan, Database System Concepts, ch. 1-2"
tags: [databases-sql, relational-model]
---
## Definition
A **database** is an organised collection of stored data. A **relational database** stores it as **tables** (relations) that are linked through shared column values. The software that stores the tables, answers queries and enforces rules is the **database management system (DBMS)**: MySQL, PostgreSQL, SQL Server, Oracle and SQLite are examples. The language used to talk to it is [[SQL]].

| Everyday term | Relational term | Meaning |
|---|---|---|
| table | relation | a set of rows with the same columns |
| row, record | tuple | one entity or one fact |
| column, field | attribute | one property, with a fixed type |
| allowed values | domain | see [[SQL Data Types]] |
| table design | schema | names, columns, types and rules, fixed before loading data |

Formally, with domains $D_1,\dots,D_n$, a relation is a finite subset $R\subseteq D_1\times\cdots\times D_n$. The **schema** changes rarely, while the **instance** (the rows) changes all the time.

## Properties
### Why more than one table
Take a shop that records every purchase in a single table with the customer's name, email and phone. Three problems follow.
- **Redundancy:** a customer with 50 purchases has the email stored 50 times.
- **Update anomaly:** changing the email means changing 50 rows. Missing one leaves two answers to the same question.
- **Insertion and deletion anomalies:** a customer without purchases cannot be stored, and deleting the last purchase deletes the customer.

Splitting into `customers`, `items` and `sales` stores each fact once. A question such as "who bought item 3 on 5 January?" is answered by joining the tables on their shared columns ([[SQL Joins]]). [[Database Normalization]] is the systematic way to split.

### How tables are linked
Each table has a [[Primary Key]] that identifies its rows. A [[Foreign Key]] in another table repeats that value to point to the row. The [[Entity-Relationship Diagram]] draws the result.

### Order and duplicates
A relation is a set, so its rows have no order and no repetition. SQL tables depart from this in one way: without a key they may contain duplicate rows, so they are **multisets**. The order is still undefined, and a query without `ORDER BY` may return rows in any order. [[Relational Algebra]] is the mathematics behind both.

### What the DBMS adds over files
- **Declarative access:** the query says what is wanted, and the optimiser chooses how, for example through a [[Database Index]].
- **Integrity:** [[SQL Constraints]] reject invalid rows, whichever program sends them.
- **Concurrency and recovery:** a [[Database Transaction]] keeps the data consistent with many users and after a crash.
- **Security:** permissions per user, table or [[SQL View]].

### Where it runs
| Place | Typical use |
|---|---|
| local, on one's own computer | learning, prototypes |
| on-premises server | company data kept in house |
| cloud server | managed backups and scaling, paid by use |

### Relational and NoSQL
**NoSQL** covers systems that do not use the relational model: document stores (MongoDB), key-value stores (Redis), wide-column stores (Cassandra) and graph databases (Neo4j). <!-- ADDED: canonical, not in source notes -->

| | Relational | NoSQL |
|---|---|---|
| Schema | fixed, declared first | flexible, often checked by the application |
| Queries | joins across any tables | designed around known access patterns |
| Scaling | mainly a larger machine; sharding is harder | built to spread over many machines |
| Good fit | transactions, reporting, linked entities | nested documents, caches, very high write volume |

> [!warning]
> The line is no longer sharp. PostgreSQL and MySQL store JSON documents, and MongoDB supports multi-document transactions. A relational database is the safer default when the queries are not known in advance.

## Examples
The course uses the public **employees** sample database of MySQL, with fabricated data: 300,024 employees, 9 departments, 331,603 department assignments and 2,844,047 salary contracts.

```sql
CREATE DATABASE IF NOT EXISTS shop;   -- an empty container
USE shop;                             -- default database for the next statements
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name        VARCHAR(40) NOT NULL
);
SELECT * FROM shop.customers;         -- database.table works without USE
```

## See also
[[SQL]], [[Primary Key]], [[Foreign Key]], [[Entity-Relationship Diagram]], [[Database Normalization]], [[Relational Algebra]], [[Types of Data]]
