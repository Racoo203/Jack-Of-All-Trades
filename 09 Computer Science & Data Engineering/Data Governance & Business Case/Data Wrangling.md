---
title: "Data Wrangling"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Evidencia 2, Data Wrangling"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Steps from the MA3001B data wrangling assignment; Wickham, Tidy Data (Journal of Statistical Software 59, 2014)"
tags: [data-governance, data-quality, data-preprocessing]
---
## Definition
**Data wrangling** is turning raw data from several sources into one table ready to analyse. The course asks for these steps, in this order:

1. **Integrate**: join the tables.
2. Check **referential integrity**.
3. Correct the **data types**.
4. Treat **missing** and **duplicated** data.
5. Analyse the **continuous** variables: impossible values, outliers, distribution, imbalance.
6. Correct the **categorical** values.

The target is a **tidy** table: one row for each observation, one column for each variable.

## Properties
### Joins that multiply rows
If a key appears $a_k$ times on the left and $b_k$ on the right, the inner join has $\sum_k a_kb_k$ rows. When the key is repeated on both sides, totals come out inflated *without any error message*. So before joining, state the relation expected (one to one, many to one), and afterwards compare the number of rows and one known total ([[SQL Joins]]).

To join two tables of detail, first summarise one of them to one row for each key.

### Types that destroy information
- Postcodes and identifiers read as numbers lose the zeros on the left. They are text.
- A column of integers with gaps may become decimal, and long identifiers may change their last digits.
- `03/04/2026` is March or April depending on the country. State the format when reading.
- Money in floating point does not add up exactly. Use decimals or cents.

### Impossible is not the same as rare
| | Example | What to do |
|---|---|---|
| **Impossible** | age 230, negative price | it is an error: correct it at the source, or mark it as missing |
| **Rare** | someone who came 31 times in a month | keep it unless there is evidence of error ([[Outlier Detection]]) |

Deleting what is rare makes the model look better and work worse, since such cases will come again.

### Duplicates
- **Exact**: the whole row repeated. Usually a load that ran twice.
- **By key**: the same identifier with different data. A rule is needed to choose, such as the most recent.
- **Approximate**: "José Pérez" and "Jose Perez G.". Normalise the text, compare only within groups (same postcode, for instance, because comparing $n$ records with each other needs $n(n-1)/2$ comparisons), and review the doubtful ones.

### Categories
Unify capital letters, spaces and accents first. Then map the variants to an official list, and make the process fail if a value appears that is not on it. An unknown value that silently becomes "Other" hides new products and new errors.

### Normality is not a requirement
It matters for certain intervals and tests, and there it is about the *residuals* or the means. Tree models do not need it. Transforming a skewed variable (logarithm) is a decision for each model ([[Data Scaling and Standardization]]).

### Leave a record
Each step in code, never by hand in a spreadsheet, with the number of rows before and after. The raw data are not modified. What learns from the data (means to impute, scales) is fitted only on training data ([[Train-Validation-Test Split]]).

## Examples
```python
import pandas as pd

members = pd.DataFrame({"member_id": ["01", "02", "03"], "plan": ["Basic", " basic", "PREMIUM"]})
payments = pd.DataFrame({"member_id": ["01", "01", "02", "09"], "amount": [30, 30, 30, 55]})

# referential integrity: payments whose member does not exist
orphans = payments[~payments["member_id"].isin(members["member_id"])]

# summarise first, then join; validate fails if a key is repeated
paid = payments.groupby("member_id", as_index=False)["amount"].sum()
table = members.merge(paid, on="member_id", how="left", validate="one_to_one")

# categories: normalise, then require the official list
table["plan"] = table["plan"].str.strip().str.lower()
assert table["plan"].isin({"basic", "premium"}).all()
```
`orphans` has one row (member 09, amount 55). It must be investigated before the join, because `how="left"` makes it disappear: the total of `table` is 90 and that of `payments`, 145. Member 03 has a missing amount, which here does mean 0.

## See also
[[Data Quality]], [[Data Profiling]], [[Missing Data Handling]], [[Outlier Detection]], [[Categorical Encoding]], [[SQL Joins]], [[Foreign Key]], [[Pandas DataFrames]], [[Feature Engineering]]
