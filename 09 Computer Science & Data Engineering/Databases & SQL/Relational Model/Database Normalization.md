---
title: "Database Normalization"
domain: "Computer Science & Data Engineering"
course: "Databases & SQL"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Databases & SQL, Module presentation"
unit: "Relational Model"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "MA3001B module page (normalization named in its purpose); Codd, Further Normalization of the Data Base Relational Model, 1972; Silberschatz, Korth & Sudarshan, Database System Concepts, ch. 7"
tags: [databases-sql, data-modeling, functional-dependencies]
---
## Definition
**Normalization** is the process of splitting tables so that each fact is stored once. It is based on **functional dependencies**: $X\to Y$ holds in $R$ if any two rows that agree on the columns $X$ also agree on $Y$,
$$
\forall t,u\in R:\quad t[X]=u[X]\ \Rightarrow\ t[Y]=u[Y].
$$

A dependency is **trivial** if $Y\subseteq X$. A set $X$ is a superkey exactly when $X$ determines every column. A **prime** attribute belongs to some candidate key (see [[Primary Key]]).

## Properties
### Normal forms
| Form | Requirement | What it removes |
|---|---|---|
| 1NF | each cell holds one value; no repeating groups | lists in a cell, columns such as `phone1`, `phone2` |
| 2NF | 1NF, and no non-prime attribute depends on **part** of a candidate key | facts about half of a composite key |
| 3NF | for each non-trivial $X\to a$, $X$ is a superkey **or** $a$ is prime | facts about a non-key column |
| BCNF | for each non-trivial $X\to a$, $X$ is a superkey | the remaining redundancy from dependencies |

Each form implies the previous one. The usual summary of 3NF is that every non-key column depends on the key, the whole key, and nothing but the key.

### BCNF implies 3NF, and 3NF implies 2NF
The first is immediate, since BCNF drops one of the two permitted cases. For the second, suppose a table in 3NF breaks 2NF. Then a non-prime $a$ depends on a proper subset $X$ of a candidate key. By 3NF, $X$ is a superkey or $a$ is prime. The second is false, and the first contradicts the minimality of the candidate key. $\blacksquare$

### Lossless decomposition (Heath's theorem)
Let $R$ have attributes $X\cup Y\cup Z$ (disjoint) and let $X\to Y$. Then $R=\pi_{XY}(R)\bowtie\pi_{XZ}(R)$, in the notation of [[Relational Algebra]].

*Proof.* ($\subseteq$) A row $(x,y,z)\in R$ gives $(x,y)$ and $(x,z)$ in the projections, and their join contains $(x,y,z)$.

($\supseteq$) Let $(x,y,z)$ be in the join. Then $(x,y,z')\in R$ for some $z'$, and $(x,y',z)\in R$ for some $y'$. Both rows agree on $X$, so $X\to Y$ gives $y=y'$. Hence $(x,y,z)=(x,y',z)\in R$. $\blacksquare$

Without the dependency, only the first inclusion holds, and the join can create rows that were never stored.

### 3NF or BCNF
3NF can always be reached while keeping every dependency checkable inside one table. BCNF cannot always. The standard example is $R(\text{student},\text{course},\text{teacher})$, where each teacher gives one course and each student has one teacher per course:
$$
\text{teacher}\to\text{course},\qquad (\text{student},\text{course})\to\text{teacher}.
$$
It is in 3NF, because *course* is prime, but not in BCNF. Splitting by the first dependency loses the ability to check the second without a join.

### When to denormalise
Normalised tables are best for systems that write often. Reports read far more than they write, so analytical databases keep some redundancy on purpose, as in a **star schema** with one table of facts and several of dimensions. The cost is that the copies must be refreshed together.

## Examples
**From one sheet to 3NF.** Order lines are recorded with key (`order_id`, `item_id`):

| order_id | item_id | item_name | qty | customer_id | customer_city |
|---|---|---|---|---|---|
| 1 | A | pen | 2 | 7 | Monterrey |
| 1 | B | ink | 1 | 7 | Monterrey |
| 2 | A | pen | 5 | 9 | Saltillo |
| 3 | B | ink | 4 | 7 | Monterrey |

Dependencies: item_id $\to$ item_name; order_id $\to$ customer_id; customer_id $\to$ customer_city; (order_id, item_id) $\to$ qty.

1. **2NF.** `item_name` depends on `item_id` alone, and the customer columns on `order_id` alone. Split into lines(order_id, item_id, qty), items(item_id, item_name) and orders(order_id, customer_id, customer_city).
2. **3NF.** In orders, `customer_city` depends on `customer_id`, which is not a key. Split into orders(order_id, customer_id) and customers(customer_id, customer_city).

Four tables remain, and "Monterrey" is stored once instead of three times.

**Is `dept_name` in `departments` a problem?** The dependencies are dept_no $\to$ dept_name and dept_name $\to$ dept_no. Both left sides are candidate keys, so the table is in BCNF.

## See also
[[Relational Database]], [[Primary Key]], [[Entity-Relationship Diagram]], [[Relational Algebra]], [[SQL Joins]]
