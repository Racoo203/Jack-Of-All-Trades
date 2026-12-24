---
title: "Data Profiling"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Calidad de Datos"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [data-governance, data-quality]
---
## Definition
**Data profiling** is examining a dataset systematically to find out what it *really* contains, before trusting it. It is automatic and descriptive, and its result is a report by column and by table.

It is close to [[Exploratory Data Analysis]], with another aim: EDA looks for relationships useful for a model, and profiling looks for problems and undocumented rules.

## Properties
### Three levels
| Level | What is measured | What it reveals |
|---|---|---|
| **Column** | type, missing values, distinct values, minimum, maximum, frequencies, text patterns | codes such as 999, mixed formats, constants |
| **Between columns** | candidate keys, functional dependencies, correlations | redundant columns, contradictions |
| **Between tables** | values of a key that are not in the other table, rows for each key | broken references, joins that multiply rows |

### Candidate keys and dependencies
- A set of columns $K$ is a candidate **key** if the number of distinct combinations equals the number of rows, and no smaller subset does ([[Primary Key]]).
- $X\to Y$ is a **functional dependency** if each value of $X$ appears with only one value of $Y$. It is checked by counting: the distinct values of $X$ and those of $(X,Y)$ must be equal in number. If `postcode → city` holds in 99.8% of the rows, the remaining 0.2% are probably errors ([[Database Normalization]]).

The data can *refute* a key or a dependency, but not prove it: that it holds today does not mean that it must. Someone from the business confirms it.

### Patterns
Replacing each letter with `A` and each digit with `9` summarises a text column. If 9,700 phone numbers have the pattern `9999999999`, 250 `99 9999 9999` and 50 `AAAA`, the three cases to treat are visible at once.

### From the report to the rules
Each finding ends in one of three ways: it is a **rule** ("age is never above 110"), an **error to correct**, or a **fact to document** ("before 2021 there was no email"). A report without this classification is not used.

### Precautions
- Automatic reports of large tables are slow. Use a random sample, and remember that rare values may not appear in it.
- The report contains real examples and extreme values, which may be personal data. It receives the same protection as the table.

## Examples
```python
import pandas as pd

def profile(df: pd.DataFrame) -> pd.DataFrame:
    return pd.DataFrame({
        "type": df.dtypes.astype(str),
        "missing_%": (df.isna().mean() * 100).round(1),
        "distinct": df.nunique(),
        "most_common": df.apply(lambda s: s.mode().iloc[0] if s.notna().any() else None),
        "share_%": df.apply(lambda s: round(s.value_counts(normalize=True).max() * 100, 1)),
    })

def determines(df, x, y):
    """Share of the values of x that appear with a single value of y."""
    return (df.dropna(subset=[x, y]).groupby(x)[y].nunique() == 1).mean()
```
If the most common age is 0 with 6% of the rows, it is not that there are many newborns: the form wrote 0 when the field was empty.

Libraries such as `ydata-profiling` or `sweetviz`, and the Data Wrangler extension of VS Code, produce the complete report.

## See also
[[Data Quality]], [[Data Wrangling]], [[Exploratory Data Analysis]], [[Outlier Detection]], [[Missing Data Handling]], [[Pandas DataFrames]], [[Primary Key]]
