---
title: "Exploratory Data Analysis"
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
source_ref: "TC2004B M2 slides (Pandas para estadistica y limpieza; Matplotlib y Seaborn), notebooks Class03_PandasNumpyMatplotlib and PandasDataFrames_DataExploration (Titanic)"
tags: [data-science-analysis, data-preprocessing]
---

## Definition
**Exploratory data analysis (EDA)** is the CRISP-DM data-understanding step: summarise and plot the data before modeling. It reveals the variables' types and distributions, data-quality problems, and the relationships worth modeling. Its output is questions and hypotheses, not conclusions.

## Properties
### Standard checklist
1. **Structure**: number of rows and columns, data types, memory (`df.info()`, `df.shape`).
2. **Univariate summaries.** Numerical variables: mean, median, standard deviation, quartiles, min and max (`df.describe()`). Categorical variables: counts and the mode (`value_counts()`).
3. **Data quality**: missing values per column ([[Missing Data Handling]]), duplicates, impossible values, [[Outlier Detection|outliers]].
4. **Distributions**: histograms and density plots for shape (skew, multimodality), and boxplots for spread and outliers.
5. **Relationships**: a scatter plot or the [[Pearson Correlation Coefficient|correlation]] matrix as a heatmap for numerical pairs; grouped summaries (`groupby`) and cross-tabulations for categorical against numerical or categorical; a pair plot.
6. **Target**: its balance (see [[Imbalanced Data Resampling]]) and how it varies with each feature.

### Mean versus median
The mean is the balance point and is pulled by outliers; the median is the middle value and is robust. When they differ a lot the distribution is skewed, and the median is the better "typical value" (incomes, prices). The M2 slides call the mean a "fingerprint" of the distribution.

### Population, sample and bias (M2 slides)
Summaries describe a sample and only estimate the population. If the sample is not representative (selection bias), every statistic inherits the bias. ML models also assume the rows are **IID**: independent and identically distributed. Time series, grouped data (repeated measures on the same customer) and data whose distribution drifts break that assumption, and the [[Train-Validation-Test Split]] has to respect the dependence.

### Correlation is not the whole story
Pearson $r$ measures only linear association. Strong non-linear relationships can have $r\approx0$, and a single outlier can create or hide a large $r$. Always look at the scatter plot as well.

## Examples
```python
import pandas as pd, seaborn as sns, matplotlib.pyplot as plt
df = pd.read_csv("titanic.csv")
df.info(); df.describe(); df["Survived"].value_counts(normalize=True)
df.groupby("Sex")["Survived"].mean()                 # survival rate by sex
sns.histplot(df, x="Age", hue="Survived")
sns.boxplot(df, x="Pclass", y="Fare")
sns.heatmap(df.select_dtypes("number").corr(), annot=True, cmap="coolwarm")
```
On the Titanic data this shows about 38% survivors overall (the target is imbalanced), much higher survival for women and for first class, missing ages to handle, and a strongly right-skewed fare.

## See also
[[Pandas DataFrames]], [[Missing Data Handling]], [[Outlier Detection]], [[Pearson Correlation Coefficient]], [[CRISP-DM]], [[Types of Data]], [[Data Profiling]]
