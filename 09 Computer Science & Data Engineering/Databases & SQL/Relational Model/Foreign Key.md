---
title: "Foreign Key"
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
source_ref: "MA3001B deck 01-02, Intro & Relational Schemas (foreign keys); MySQL 8.0 Reference Manual, FOREIGN KEY Constraints"
tags: [databases-sql, keys, relational-model]
---
## Definition
A **foreign key** is a column, or set of columns, in one table whose values must match a key of another table. The table that holds it is the **child** (referencing) table. The table it points to is the **parent** (referenced) table.

**Referential integrity** is the resulting rule. For a foreign key $F$ of child $C$ that references key $K$ of parent $P$,
$$
\forall c\in C:\quad c[F]\ \text{is NULL}\quad\text{or}\quad \exists\,p\in P:\ c[F]=p[K].
$$

## Properties
### What it prevents
- Inserting or updating a child row so that it points to nothing.
- Deleting or changing a parent row that is still referenced, unless an action is declared.

The two columns need compatible types. They do not need the same name: using `customer_id` in both tables is a convention that makes joins readable.

### What happens when the parent is deleted
| Clause | Effect on child rows |
|---|---|
| `RESTRICT`, `NO ACTION` (default) | the delete is rejected |
| `CASCADE` | the matching child rows are deleted too |
| `SET NULL` | the reference becomes `NULL`; the column must allow it |

The same actions exist for `ON UPDATE`.

### The direction matters
`ON DELETE CASCADE` goes from parent to child only. Deleting customer 4 deletes that customer's sales. Deleting one of the sales leaves the customer untouched.

> [!warning]
> A cascade can remove far more than the statement shows. In the employees database every foreign key cascades, so deleting one row of `employees` also deletes that person's salaries, titles and department history. For records that must be kept, such as invoices, `RESTRICT` is safer.

### Relationship types
| Relationship | How it is built |
|---|---|
| one-to-many | foreign key in the "many" table |
| one-to-one | foreign key that is also `UNIQUE` |
| many-to-many | a **linking table** with two foreign keys, such as `dept_emp` |

Foreign keys show where the joins are, which makes them the first thing to look for in an unknown database.

### Cost
Each insert in the child looks up the parent. MySQL requires an index on the foreign key columns and creates one if it is missing. Other systems, such as PostgreSQL, do not create it, and deletes on the parent then scan the child table. <!-- ADDED: canonical, not in source notes -->

## Examples
```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name        VARCHAR(40) NOT NULL
);
CREATE TABLE sales (
    purchase_no INT AUTO_INCREMENT PRIMARY KEY,
    purchased   DATE NOT NULL,
    customer_id INT,
    amount      DECIMAL(8,2),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
        ON DELETE CASCADE
);
```
With customers 1, 2 and 3 stored:

| Statement | Result in MySQL 8.0 |
|---|---|
| insert a sale for customer 9 | error 1452, foreign key constraint fails |
| insert a sale with `customer_id = NULL` | accepted |
| `DELETE FROM customers WHERE customer_id = 1` | customer 1 and all their sales disappear |

If every sale must have a customer, the column also needs `NOT NULL`.

## See also
[[Primary Key]], [[SQL Constraints]], [[SQL Joins]], [[Entity-Relationship Diagram]], [[Relational Database]]
