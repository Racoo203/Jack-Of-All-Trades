---
title: "SQL Injection"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 3, Security Assessment"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B slides 3.1.2 and laboratory on SQL injection (DVWA); OWASP SQL Injection Prevention Cheat Sheet"
tags: [information-security, web-security, sql]
---
## Definition
**SQL injection** happens when an application builds a query by joining text that comes from the user, and that text ends up being *part of the instruction* instead of a value. It is CWE-89.

## Properties
### Why it works
```sql
SELECT id, first FROM users WHERE id = '<input>'
```
If the input contains a quotation mark, it closes the string, and what follows is SQL. The database cannot know which part was written by the programmer: it receives a single text.

### What is achieved
| Input | Effect |
|---|---|
| `'` | syntax error: a sign that it is vulnerable |
| `1' OR '1'='1` | the condition is always true, returns all the rows |
| `' UNION SELECT a, b FROM other --` | adds rows of another table; `--` cancels the rest |
| `' UNION SELECT table_name, NULL FROM information_schema.tables --` | the list of tables |

`UNION` requires the same number of columns, and that is why the attacker tests with `NULL`. In MySQL, `--` needs a space afterwards, and `#` is also a comment.

### Blind injection
If the page does not show the result or the error, one asks *yes or no* questions: does the page change with `AND 1=1` and `AND 1=2`? Or by time, with `SLEEP(10)`. With $k$ characters of 7 bits, some $7k$ questions suffice by binary search. Hiding the errors delays, and does not protect.

> [!warning] Course deck
> The slide says that `' UNION SELECT SLEEP(10);--` returns all the records of the table. It does not: it makes the database wait 10 seconds, which serves to detect the vulnerability. The one that returns all the rows is `' OR '1'='1`.

### The solution: parameterised queries
The instruction is sent with gaps, and the database analyses it **before** seeing the values. A value cannot change a structure that is already fixed. It holds for any content, and one does not have to think about which characters are dangerous.

Table or column names cannot be parameters. They are chosen from a fixed list in the code.

### What is not enough
- **Filtering characters**: there is always another way of writing it, and it breaks legitimate names such as O'Brien.
- **An application firewall**: useful as an additional layer, and avoidable.
- **An ORM**: it parameterises by default, but almost all allow raw SQL.
- **Stored procedures**, if inside they join text.

### Reducing the damage
The application's user, only with the necessary permissions: a page that reads products does not need `DROP`, nor the table of passwords ([[Access Control]]). Passwords stored with a slow function and salt ([[Secrets Management]]).

### The same with other languages
Commands of the system, LDAP, and also **prompt injection** in language models: there the instructions and the data travel in the same text, and there is no equivalent of the parameterised query yet.

## Examples
```python
import sqlite3
db = sqlite3.connect(":memory:")
db.executescript("""CREATE TABLE users(id TEXT, first TEXT, user TEXT, password TEXT);
INSERT INTO users VALUES('1','Ana','ana','5f4d'),('2','Luis','luis','e99a'),('3','Eva','eva','8d35');""")

def unsafe(x): return db.execute(f"SELECT id, first FROM users WHERE id = '{x}'").fetchall()
def safe(x):   return db.execute("SELECT id, first FROM users WHERE id = ?", (x,)).fetchall()

print(unsafe("1"))
print(unsafe("1' OR '1'='1"))
print(unsafe("' UNION SELECT user, password FROM users --"))
print(safe("1' OR '1'='1"))
# [('1', 'Ana')]
# [('1', 'Ana'), ('2', 'Luis'), ('3', 'Eva')]
# [('ana', '5f4d'), ('eva', '8d35'), ('luis', 'e99a')]
# []
```
The first is normal use. The second returns everybody, and the third the users with their stored passwords. The last one, with a parameter, looks for someone whose identifier is *literally* `1' OR '1'='1`, and finds nobody.

## See also
[[OWASP Top 10]], [[Secure Software Development]], [[Access Control]], [[Penetration Testing]], [[Secrets Management]]
