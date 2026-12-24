---
title: "Pandas DataFrames"
domain: "Computer Science & Data Engineering"
course: "Python for Data Science"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 2 - Adquisicion y preparacion de datos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B M2 slides (Pandas para estadistica y limpieza de datos; Transformacion de datos: agregacion con GroupBy); notebook Data_cleaning (NFL data); pandas User Guide; Wickham, Tidy Data, J. Stat. Software 59 (2014)"
tags: [data-science-analysis, python, pandas]
---

## Definition
**pandas** is the Python library for tabular data. Its two core objects are:
- a **Series**: a one-dimensional labelled array (values plus an **index**);
- a **DataFrame**: a two-dimensional table of columns, each a Series sharing one row index; columns may have different dtypes.

It solves the problem of loading, cleaning, reshaping and summarising real data sets with **vectorised** operations on whole columns instead of Python loops over lists and dictionaries, which is the contrast the course draws between plain Python and pandas.

## Properties
### Loading and inspecting
`pd.read_csv`, `read_excel`, `read_sql` load data; `df.head()`, `df.info()` (dtypes, non-null counts), `df.describe()` (count, mean, std, min, quartiles, max for numeric columns), `df.shape` and `df.dtypes` give the first look in [[Exploratory Data Analysis]]. `df.isna().mean()` gives the fraction missing per column.

### Selection
- `df['col']` (a Series) and `df[['a','b']]` (a DataFrame).
- `df.loc[row_labels, col_labels]` selects by label; slices *include* the end label.
- `df.iloc[i, j]` selects by integer position; slices exclude the end, as in Python.
- Boolean masks: `df[(df.age > 30) & (df.city == 'MTY')]` (use `&`, `|`, `~` and parentheses, not `and`/`or`).

### Missing values
Missing values are `NaN` (or `NA`/`NaT`). `dropna()` removes rows or columns; `fillna(value)` imputes, e.g. with the column mean, median or mode, as in the course slides (`df[col].fillna(df[col].median())`). The choice and its risks are in [[Missing Data Handling]].

### Split-apply-combine
`df.groupby(keys)` splits rows into groups, applies an aggregation per group and combines the results: `df.groupby('region')['sales'].agg(['count','sum','mean'])` is the analogue of [[SQL Aggregate Functions|SQL]] `SELECT region, COUNT(*), SUM(sales) ... GROUP BY region`. `transform` returns a result aligned to the original rows (e.g. group-wise standardisation), and `apply` runs an arbitrary function per group.

### Combining and reshaping
- `pd.merge(left, right, on='key', how='inner'|'left'|'outer')` is a SQL-style join ([[SQL Joins]]); `pd.concat` stacks frames.
- **Tidy data**: each variable is a column, each observation a row, each type of observational unit a table. `melt` turns wide data into long (tidy) form and `pivot_table` turns long into wide.

### Vectorisation and dtypes
Column arithmetic (`df.a / df.b`), `.str` string methods and `.dt` datetime accessors run in compiled code and are typically orders of magnitude faster than `for` loops or row-wise `apply`. Converting repeated strings to `category` saves memory and is the input to encodings in [[Categorical Encoding]].

### Pitfalls
- **Chained assignment** `df[df.x > 0]['y'] = 0` may modify a temporary copy (the `SettingWithCopyWarning`); write `df.loc[df.x > 0, 'y'] = 0`.
- `inplace=True` returns `None`; reassigning its result loses the frame.
- Index alignment: arithmetic between two Series aligns on the index, so mismatched indices produce `NaN` rather than an error.

## Examples
```python
import pandas as pd
df = pd.read_csv('wholesale.csv')
df.info(); df.describe()
print(df.isna().mean().sort_values(ascending=False).head())   # missing share
df['Fresh'] = df['Fresh'].fillna(df['Fresh'].median())
by_region = (df.groupby('Region')[['Fresh', 'Milk']]
               .agg(['sum', 'mean'])
               .round(1))
long = df.melt(id_vars=['Channel', 'Region'],
               var_name='category', value_name='spend')   # tidy form
```

## See also
[[Exploratory Data Analysis]], [[Missing Data Handling]], [[Categorical Encoding]], [[Feature Engineering]], [[Types of Data]]
