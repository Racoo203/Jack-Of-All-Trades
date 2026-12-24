---
title: "SQL Data Types"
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
source_ref: "MA3001B deck 01-02, Intro & Relational Schemas (data types); MySQL 8.0 Reference Manual, Data Types"
tags: [databases-sql, data-types]
---
## Definition
The **data type** of a column fixes the values it accepts, the operations that make sense and the storage it uses. It is the first integrity rule of a table: a `DATE` column cannot hold "tomorrow". The names and limits below are those of MySQL 8.0.

## Properties
### Text
| Type | Length | Use |
|---|---|---|
| `CHAR(n)` | fixed, $n\le 255$ | codes of constant length, such as `dept_no CHAR(4)` |
| `VARCHAR(n)` | up to $n$, limited by the 65,535 bytes of a row | names, emails |
| `TEXT` | up to 65,535 bytes | long free text |
| `ENUM('M','F')` | one value of a fixed list | small, stable lists |

$n$ counts **characters**, not bytes: 'José' has 4 characters and 5 bytes in UTF-8. Digits stored as text, such as phone numbers or postal codes, keep their leading zeros but should not be used in arithmetic.

> [!warning]
> Adding a value to an `ENUM` means changing the table. If the list can grow, a small reference table with a [[Foreign Key]] is easier to maintain.

### Whole numbers
`TINYINT`, `SMALLINT`, `MEDIUMINT`, `INT` and `BIGINT` use 1, 2, 3, 4 and 8 bytes. With $b$ bits, a signed type holds $-2^{b-1}$ to $2^{b-1}-1$ and an `UNSIGNED` one holds $0$ to $2^b-1$. For `INT`, that is up to 2,147,483,647, or 4,294,967,295 unsigned.

### Fixed point
`DECIMAL(p, s)` stores exact decimals with **precision** $p$, the total number of digits, and **scale** $s$, the digits after the point. The number 10.523 has precision 5 and scale 3. `DECIMAL(5,3)` therefore holds up to 99.999.

### Floating point
| Type | Bytes | Significand bits | Reliable decimal digits |
|---|---|---|---|
| `FLOAT` | 4 | 24 (23 stored) | about 7 |
| `DOUBLE` | 8 | 53 (52 stored) | about 15 |

<!-- CORRECTED: the slide lists 23 and 53 as the maximum number of digits of FLOAT and DOUBLE; they count binary digits of the significand, which is about 7 and 15 decimal digits -->

Values are rounded to the nearest binary fraction. Storing 1234567.89 in a `FLOAT` gives 1234567.875, and a `FLOAT` column holding 0.1 fails the test `f = 0.1`. In a `DECIMAL(10,2)` column both are exact. **Use `DECIMAL` for money.**

### Dates and times
| Type | Holds | Example |
|---|---|---|
| `DATE` | a day | `'2024-05-15'` |
| `DATETIME` | a day and time, with no time zone | `'2024-05-15 09:30:00'` |
| `TIMESTAMP` | a moment, stored in UTC and shown in the session's time zone | range 1970 to January 2038 |

A timestamp counts the seconds since 1 January 1970, 00:00:00 UTC. For 25 July 2018 at 00:00 UTC the count is 1,532,476,800.
<!-- CORRECTED: the slide gives 1,535,155,200 for 25 July 2018; that number is 25 August 2018, 00:00 UTC -->

### Blobs and JSON
`BLOB` stores binary content and `JSON` stores validated documents. Large files are usually kept outside the database, with only their path in a column. <!-- ADDED: canonical, not in source notes -->

### Effect on speed
Comparing a column with a value of another type forces a conversion on every row and can disable an index. If `phone` is `VARCHAR`, write `phone = '811234'`, not `phone = 811234` (see [[Database Index]]).

## Examples
```sql
CREATE TABLE payments (
    payment_id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    currency   CHAR(3)       NOT NULL,        -- 'MXN'
    amount     DECIMAL(12,2) NOT NULL,        -- exact
    method     ENUM('card','cash','transfer') NOT NULL,
    paid_at    TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```
In the course's script, the procedure `filter_salary` takes its limits as `FLOAT`. Salaries there are integers, so it works, but `DECIMAL(10,2)` is the right type (see [[Stored Procedure]]).

## See also
[[SQL Constraints]], [[Relational Database]], [[Types of Data]], [[SQL]]
