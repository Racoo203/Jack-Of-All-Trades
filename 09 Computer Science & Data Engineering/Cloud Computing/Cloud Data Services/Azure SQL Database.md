---
title: "Azure SQL Database"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Class 3, cloud services with SQL databases"
unit: "Cloud Data Services"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B clase3.ipynb and the SQL deployment activities; Microsoft Learn, Azure SQL Database free offer, serverless tier and firewall rules"
tags: [cloud-computing, azure, sql]
---
## Definition
**Azure SQL Database** is SQL Server offered as a managed service (PaaS, see [[Cloud Service Models]]): Azure installs it, updates it and makes the backups, and you create tables and write queries ([[SQL]]).

There are two objects to create. The **logical server** has the address (`name.database.windows.net`), the administrator and the firewall rules. The **database** has the data and the price tier.

## Properties
### Creating one
1. A resource group ([[Azure Resource Hierarchy]]).
2. The server: unique name, region and authentication. The class uses SQL authentication (user and password); Microsoft Entra authentication avoids the password.
3. The database: size, and what happens when the free quota ends.
4. The network: add your own address to the firewall. Clients connect to port 1433.

### Price
- **Provisioned**: a fixed capacity, charged all the time.
- **Serverless**: capacity moves between a minimum and a maximum and is charged by the second. It can **pause** when idle, and then only the storage is charged.
- **Free offer**: up to 10 databases per subscription, each with 100,000 vCore-seconds and 32 GB per month. When it runs out, the database pauses until next month or continues with charges. For class work choose the pause.

100,000 vCore-seconds are 27.8 hours of one vCore, and not a whole month.

### The first connection can fail
A paused database wakes up when somebody connects, and that first attempt usually fails. Short failures also happen in normal operation. So the program must **retry**, waiting longer each time ($1,2,4,\dots$ seconds: *exponential backoff*).

### Never build a query by joining text
If the value comes from a user, joining it into the text allows **SQL injection**. With `city = "x' OR 1=1 --"`, the joined query returns every row and the parameterised one returns none. In `pyodbc` the parameter is written `?`.

### Different from MySQL
The language is T-SQL. `SELECT TOP 5` replaces `LIMIT 5`, `DATEDIFF(day, a, b)` takes the unit first, and names with spaces go in `[brackets]`.

## Examples
Tested against SQL Server 2022 in a local container, with a different server name:

```python
import os, time
import pandas as pd
import pyodbc

def connect(attempts=5):
    conn_str = (
        "DRIVER={ODBC Driver 18 for SQL Server};"
        f"SERVER={os.environ['SQL_SERVER']},1433;"
        f"DATABASE={os.environ['SQL_DATABASE']};"
        f"UID={os.environ['SQL_USER']};PWD={os.environ['SQL_PASSWORD']};"
        "Encrypt=yes;Connection Timeout=30;"
    )
    for i in range(attempts):
        try:
            return pyodbc.connect(conn_str)
        except pyodbc.OperationalError:
            if i == attempts - 1:
                raise
            time.sleep(2 ** i)

conn = connect()
query = "SELECT id, placed, total FROM orders WHERE city = ? AND total > ?"
df = pd.read_sql(query, conn, params=["Monterrey", 50])
conn.close()
```

**The error in the class notebook.** `Can't open lib 'ODBC Driver 17 for SQL Server'` means that the driver is not installed on the computer. `pip install pyodbc` does not include it: it is installed separately, and the name in the connection string must be the installed version. `pyodbc.drivers()` lists them.

**Predicting a date** (the evaluation activity). A regression needs a number, so the date is first turned into days since a fixed day, `DATEDIFF(day, '2000-01-01', ModifiedDate)`, and the prediction is turned back. The error is then in days. It is also worth asking whether the columns can explain the target: the date on which a row was edited may say little about the customer.

## See also
[[SQL]], [[Relational Database]], [[SELECT Statement]], [[Object Storage]], [[Azure Data Factory]], [[Cloud Security]], [[Pandas DataFrames]]
