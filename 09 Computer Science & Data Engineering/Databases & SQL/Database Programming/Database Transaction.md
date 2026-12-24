---
title: "Database Transaction"
domain: "Computer Science & Data Engineering"
course: "Databases & SQL"
unit: "Database Programming"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "MySQL 8.0 Reference Manual, InnoDB Transaction Model; Silberschatz, Korth & Sudarshan, Database System Concepts, ch. 17-18; Berenson et al., A Critique of ANSI SQL Isolation Levels, SIGMOD 1995"
tags: [databases-sql, transactions, concurrency]
---
## Definition
A **transaction** is a sequence of statements treated as one unit: either all of its changes are kept (`COMMIT`) or none is (`ROLLBACK`).

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 30 WHERE id = 1;
UPDATE accounts SET balance = balance + 30 WHERE id = 2;
COMMIT;
```
Without it, a failure between the two updates would make 30 disappear.

## Properties
### ACID
| Property | Guarantee | Main mechanism |
|---|---|---|
| **Atomicity** | all or nothing | undo log |
| **Consistency** | declared rules hold after commit | [[SQL Constraints]], plus correct application code |
| **Isolation** | concurrent transactions interfere only as the level allows | locks, row versions |
| **Durability** | committed changes survive a crash | write-ahead (redo) log |

By default MySQL runs in **autocommit** mode, where each statement is its own transaction. DDL statements such as `CREATE TABLE` commit implicitly, so they cannot be rolled back.

### Anomalies
- **Dirty read:** reading a change that was not committed.
- **Non-repeatable read:** reading the same row twice and finding a new committed value.
- **Phantom:** repeating a search and finding new rows.
- **Lost update:** two transactions read the same value, each computes a new one, and the second write erases the first.

### Isolation levels
What the SQL standard permits at each level:

| Level | Dirty read | Non-repeatable read | Phantom |
|---|---|---|---|
| `READ UNCOMMITTED` | possible | possible | possible |
| `READ COMMITTED` | no | possible | possible |
| `REPEATABLE READ` | no | no | possible |
| `SERIALIZABLE` | no | no | no |

MySQL's InnoDB uses `REPEATABLE READ` by default. PostgreSQL uses `READ COMMITTED`. InnoDB gives ordinary reads a snapshot taken at the first read, so they do not see phantoms either. Stricter levels reduce concurrency or cause more retries.

### Serializability
A schedule of interleaved operations is **serializable** if it has the same effect as running the transactions one after another in some order. Two operations **conflict** if they come from different transactions, touch the same item, and at least one writes. Draw a graph with an edge $T_i\to T_j$ when an operation of $T_i$ conflicts with a later one of $T_j$. The schedule is conflict-serializable iff the graph has no cycle.

*Proof.* If there is no cycle, a topological order of the graph lists the transactions so that every conflicting pair keeps its order. Non-conflicting neighbours can be swapped without changing the result, so the schedule can be turned into that serial order. Conversely, an equivalent serial order must respect every edge, which is impossible along a cycle. $\blacksquare$

### Locks and deadlock
`SELECT ... FOR UPDATE` reads and locks the rows until the end of the transaction. If $T_1$ holds $A$ and waits for $B$ while $T_2$ holds $B$ and waits for $A$, there is a **deadlock**. InnoDB detects it and rolls one back, and the application must retry. Locking rows always in the same order avoids most deadlocks.

## Examples
**Rollback after a rule fails.** With balances 100 and 50 and `CHECK (balance >= 0)`, transfer 500 from account 1, adding first:
1. add 500 to account 2: accepted;
2. subtract 500 from account 1: error 3819, check violated;
3. `ROLLBACK`: both balances return to 100 and 50.

The error cancels only the failing statement. Without the explicit `ROLLBACK`, a later `COMMIT` would keep the first update.

**Lost update.** Two sessions add 10 to a balance of 50 at the same time. Each reads the value into a variable, waits, and writes the variable plus 10. In MySQL with the default level the final balance was **60**, not 70. Two fixes:
```sql
UPDATE accounts SET balance = balance + 10 WHERE id = 2;     -- read and write in one step
SELECT balance FROM accounts WHERE id = 2 FOR UPDATE;        -- or lock before computing
```

**Two reads.** One session reads a balance of 100, another adds 1 and commits, and the first reads again. Under `READ COMMITTED` it saw 101. Under `REPEATABLE READ` both reads gave the same value.

## See also
[[SQL Constraints]], [[Relational Database]], [[Stored Procedure]], [[SQL]], [[Database Index]]
