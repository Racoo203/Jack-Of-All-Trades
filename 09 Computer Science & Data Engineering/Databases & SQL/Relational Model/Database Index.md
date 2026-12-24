---
title: "Database Index"
domain: "Computer Science & Data Engineering"
course: "Databases & SQL"
unit: "Relational Model"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "MySQL 8.0 Reference Manual, Optimization and Indexes; Winand, SQL Performance Explained; Silberschatz, Korth & Sudarshan, Database System Concepts, ch. 14"
tags: [databases-sql, performance, data-structures]
---
## Definition
A **database index** is a separate, ordered structure that stores the values of some columns together with pointers to their rows. It lets the DBMS find rows without reading the whole table, as the index of a book does.

Without a usable index the DBMS does a **full table scan**, which costs $O(n)$ ([[Big-O Notation]]). With one, it descends a tree in $O(\log n)$ and reads only the matching rows.

## Properties
### B+ tree
Most indexes are **B+ trees**, a wide and always balanced relative of the [[Binary Search Tree]]. Each node is one disk page with many sorted keys, and all rows or pointers are in the leaves, which are linked in order. The search inside a node is a [[Binary Search]].

With $f$ children per node, a tree of height $h$ reaches about $f^h$ leaves, so
$$
h\approx\log_f n .
$$
An estimate for MySQL's 16 KB pages: an entry with an 8-byte key and a 6-byte pointer gives $f\approx1170$. If a leaf holds 16 rows of 1 KB, three levels cover $1170^2\cdot16\approx2.2\times10^7$ rows. Millions of rows are three page reads away.

### Hash indexes
A hash index ([[Hashing Tables]]) finds equal values in $O(1)$ on average. It cannot answer ranges, sorting or prefixes, since hashing destroys the order. This is why the B+ tree is the default.

### Clustered and secondary
In InnoDB the table itself is a B+ tree sorted by the [[Primary Key]] (**clustered** index). A **secondary** index stores its columns plus the primary key, so using it takes two descents: one to find the key and one to fetch the row. If the index already contains every column of the query, the second is skipped. That is a **covering index**.

### What an index can serve
For an index on `(last_name, first_name)`, sorted like a phone book:

| Condition | Uses the index? |
|---|---|
| `last_name = 'Markovitch'` | yes |
| `last_name = '...' AND first_name = '...'` | yes, both columns |
| `last_name LIKE 'Mar%'` | yes, it is a range |
| `first_name = 'Margareta'` | no, the first column is missing |
| `last_name LIKE '%vitch'` | no, the prefix is unknown |
| `UPPER(last_name) = '...'` | no, the index stores `last_name`, not its function |

The **leftmost-prefix rule** covers the first four rows. For the last, rewrite the condition with the column alone: `hire_date >= '1995-01-01' AND hire_date < '1996-01-01'` instead of `YEAR(hire_date) = 1995`.

### When an index does not help
- **Low selectivity:** if a condition matches a large share of the table, a scan is faster than thousands of separate row reads.
- **Small tables:** they fit in a few pages.
- **Writes:** each insert, delete or update of an indexed column must also update the index, and each index takes space.

Index the columns used to join, to filter selectively and to sort, then measure. Primary and unique keys already have an index.

## Examples
On the employees database (300,024 rows), searching for a last name with 181 matches:

```sql
EXPLAIN ANALYZE SELECT * FROM employees WHERE last_name = 'Markovitch';
CREATE INDEX idx_name ON employees (last_name, first_name);
EXPLAIN ANALYZE SELECT * FROM employees WHERE last_name = 'Markovitch';
```

| | Plan | Rows read | Time in one run |
|---|---|---|---|
| before | table scan | 300,024 | 94 ms |
| after | index lookup | 181 | 0.6 ms |

The times depend on the machine, but the rows read do not. With the same index, a search by `first_name` alone and one with `UPPER(last_name)` both went back to a full scan. Selecting only `first_name` showed `Using index`, a covering index.

## See also
[[Binary Search]], [[Hashing Tables]], [[Primary Key]], [[SELECT Statement]], [[SQL Joins]], [[Virtual Memory Model]]
