---
title: "Feature Engineering"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 2 - Adquisicion y preparacion de datos"
unit: "Data Preparation"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B M2 slides (Transformacion de datos: discretizacion, construccion de atributos, agregacion con groupby), syllabus week 2 and week 5 (feature selection), M3 notebook DTClassifiers (Feature Engineering)"
tags: [data-science-analysis, data-preprocessing]
---

## Definition
**Feature engineering** creates, transforms and selects the input variables of a model so that the structure in the data is easier to learn. In the course it covers:
- **Constructing attributes**: derive new variables from existing ones, such as ratios, totals, date parts and interactions.
- **Discretisation**: replace values by intervals or higher-level concepts.
- **Aggregation**: summarise detailed records to a coarser level with split-apply-combine.
- **Feature selection**: keep the variables that help and drop those that do not.

Scaling and encoding are covered separately in [[Data Scaling and Standardization]] and [[Categorical Encoding]].

## Properties
### Discretisation and concept hierarchies
Replace a variable's values by more abstract ones. A street becomes a neighbourhood, a country becomes a continent, and an age of 30 becomes "young adult". Numerical binning can use equal-width bins, equal-frequency bins (quantiles, `pd.qcut`) or bins chosen by domain knowledge. Discretisation reduces noise and handles non-linear effects in linear models, at the cost of information inside each bin.

### Aggregation: split, apply, combine
Hadley Wickham's pattern, which `pandas` `groupby` implements:
1. split the table by a key;
2. apply a function (sum, count, mean) to each group;
3. combine the results into a new table.

It is the counterpart of SQL `SELECT region, COUNT(*) FROM t GROUP BY region`. Aggregated data have less variability (daily sales $\to$ monthly totals), and per-entity aggregates such as a customer's mean spend become features.

### Feature selection
Choosing which features to keep (filter, wrapper and embedded methods, and why selection must happen inside each [[Cross-Validation]] fold) is covered in [[Feature Selection]].

### Why engineering matters
Garbage in, garbage out. A good feature can beat a better algorithm: a ratio such as debt / income carries information that a linear model cannot build from the two raw columns.

## Examples
- **Course (Seattle weather, DTClassifiers notebook).** Extracting `month` from the date and adding it to precipitation, minimum temperature and wind gives a depth-4 tree a direct seasonal variable. Its test accuracy, $0.747$, is in the same range as the notebook's other trees ($0.744$ to $0.754$). Temperature already carries the season, so a feature that sounds informative can add little when another feature encodes the same information.
- **Wholesale customers (M2 slides).** `df.groupby("Region")[["Fresh","Milk","Grocery"]].sum()` gives spending per region. A derived `Total` column (the row sum) answers "which region and channel spends most".

## See also
[[Categorical Encoding]], [[Data Scaling and Standardization]], [[Missing Data Handling]], [[Pandas DataFrames]], [[Regularization]], [[Decision Tree]]
