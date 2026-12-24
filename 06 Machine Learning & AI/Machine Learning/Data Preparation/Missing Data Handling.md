---
title: "Missing Data Handling"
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
source_ref: "TC2004B M2 notebook Data_cleaning_New (NFL play-by-play), M2 Actividad 2 Preprocesamiento; Little and Rubin, Statistical Analysis with Missing Data"
tags: [data-science-analysis, data-preprocessing]
---

## Definition
**Missing data handling** decides what to do with absent values (NaN, None, empty strings, sentinel codes such as 999). The right treatment depends on *why* a value is missing:
- **MCAR (missing completely at random)**: missingness is unrelated to anything. An example is a sensor that fails at random.
- **MAR (missing at random)**: missingness depends on *observed* variables. For example, older respondents skip an income question more often.
- **MNAR (missing not at random)**: missingness depends on the missing value itself. For example, high earners hide their income.

The course notebook's first question is the same: figure out *why* the data are missing. A value that does not exist (a house without a pool has no pool area) should not be imputed at all. A value that exists but was not recorded may be imputed.

## Properties
### Deletion
- **Listwise (row) deletion** (`df.dropna()`): unbiased only under MCAR, and it loses power. With many columns it can discard most rows.
- **Column deletion** (`df.dropna(axis=1)`): for columns that are mostly empty or not needed.
- **Threshold** (`dropna(thresh=k)`): keep the rows with at least $k$ non-missing values.

### Simple imputation
- **Constant**: `fillna(0)` or a category "Missing". This is right when missing means none.
- **Mean or median** for numerical columns, **mode** for categorical ones. It keeps the mean but shrinks the variance and weakens correlations. The median is safer with skewed data.
- **Forward or backward fill** (`ffill`, `bfill`): for ordered data such as time series. `ffill` uses the previous valid value, and `bfill` the next one, which uses future information.

### Model-based imputation
<!-- ADDED: canonical, not in course sources -->
- **k-NN imputation**: average the values of the $k$ most similar rows.
- **Iterative (MICE) imputation**: regress each incomplete variable on the others, cycling until stable.
- **Multiple imputation**: create several imputed datasets and pool the results, so the uncertainty of imputation reaches the standard errors.

Adding a binary indicator "was missing" lets a model use the missingness itself, which helps under MNAR.

### Avoid leakage
Fit the imputer (the mean, the k-NN index) on the training set only, then apply it to validation and test data (see [[Train-Validation-Test Split]]). A `sklearn.pipeline.Pipeline` with `SimpleImputer` does this automatically inside [[Cross-Validation]].

## Examples
In the course notebook the NFL play-by-play data have about **24.9%** of all cells missing. Dropping every row with a NaN would leave nothing. Many NaNs there are structural: a play without a penalty has no penalty yards, so the right fill is 0. Others are genuinely unrecorded.

Toy frame with columns `a = [1, NaN, 2, NaN]`, `b = [NaN, 3, 3, 4]`:
- `fillna(0)` sets every gap to 0.
- Mean imputation of `b` fills $10/3\approx3.33$.
- `ffill` on `a` gives `[1, 1, 2, 2]`.
- `dropna()` keeps no row, since every row has a gap.

## See also
[[Exploratory Data Analysis]], [[Outlier Detection]], [[Feature Engineering]], [[Train-Validation-Test Split]], [[Pandas DataFrames]], [[Data Wrangling]], [[Data Quality]]
