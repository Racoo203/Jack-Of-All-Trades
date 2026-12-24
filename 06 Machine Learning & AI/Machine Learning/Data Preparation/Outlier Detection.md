---
title: "Outlier Detection"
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
source_ref: "TC2004B M2 notebook ml_hwk2 (Extra: Outliers), M4 notebook Forecasting (IsolationForest on Seattle weather); Liu, Ting and Zhou, Isolation Forest (2008)"
tags: [data-science-analysis, data-preprocessing, anomaly-detection]
---

## Definition
An **outlier** is an observation far from the bulk of the data. It may be an error (a typo, a unit mix-up, a sensor fault) or a genuine rare event (fraud, a storm). **Outlier detection** flags such points so they can be checked and then corrected, removed, capped, or kept and modeled.

## Properties
### IQR (boxplot) rule
With quartiles $Q_1,Q_3$ and $\mathrm{IQR}=Q_3-Q_1$, flag $x$ outside
$$
[\,Q_1-1.5\,\mathrm{IQR},\ Q_3+1.5\,\mathrm{IQR}\,].
$$
These are the boxplot whiskers. The rule is robust, because quartiles barely move when outliers are added, and it does not assume normality. For a normal distribution the fences sit at about $\pm2.7\sigma$ and flag about 0.7% of points.

### Z-score rule
Flag $\lvert z\rvert=\lvert x-\bar x\rvert/s>3$. It is simple, but the mean and $s$ are themselves inflated by the outliers (masking). The robust version uses the median and the MAD (see [[Time Series Outlier Detection]]).

### Isolation Forest
Build random trees that split on a random feature at a random threshold. Anomalies are few and different, so they are isolated in fewer splits. The anomaly score comes from the average path length $h(x)$ over the trees:
$$
s(x)=2^{-\mathbb E[h(x)]/c(n)},
$$
where $c(n)$ is the average path length of an unsuccessful search in a binary search tree of $n$ points. Scores near $1$ are anomalies, and scores well below $0.5$ are normal. It works in many dimensions without distances and is fast. scikit-learn's `decision_function` is shifted so that negative values are anomalous; the threshold is set by `contamination` or chosen by hand.

### What to do with an outlier
Check it against the domain first. Correct errors. Remove points only when they are invalid, never just because they hurt the fit. For valid extremes, consider robust methods (the median, tree models, robust scaling) or capping (winsorising). In regression, influence matters more than extremeness (see [[Regression Diagnostics - Outliers and Influential Observations]]).

## Examples
Data $2,3,3,4,5,5,6,7,30$: $Q_1=3$, $Q_3=6$, $\mathrm{IQR}=3$, so the upper fence is $10.5$ and $30$ is flagged. With the z rule: $\bar x\approx7.2$, $s\approx8.7$, so $z(30)\approx2.62<3$ and $30$ escapes. This is masking: the outlier inflates the very $s$ used to detect it.

The Forecasting notebook fits `IsolationForest` on the Seattle weather series and colours days with `decision_function < -0.03` as outliers. These are mostly extreme-precipitation days, removed before fitting SARIMA (see [[SARIMA Model]]).

## See also
[[Exploratory Data Analysis]], [[Time Series Outlier Detection]], [[Regression Diagnostics - Outliers and Influential Observations]], [[Data Scaling and Standardization]], [[DBSCAN]], [[Data Wrangling]]
