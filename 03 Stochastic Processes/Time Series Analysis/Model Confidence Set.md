---
title: "Model Confidence Set"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 3 - Predictive Analytics"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 3 readings; Hansen, Lunde and Nason (2011), The model confidence set; Patton (2011), Volatility forecast comparison using imperfect volatility proxies"
tags: [big-data-in-finance, time-series-analysis, time-series, forecasting, hypothesis-testing]
---
## Definition
The **model confidence set (MCS)** is a set $\widehat{\mathcal M}$ of forecasting models, built from data, that contains the best model or models with probability at least $1-\alpha$ asymptotically. "Best" means lowest expected loss. It is to models what a [[Confidence Interval|confidence interval]] is to a parameter: informative data give a small set, and uninformative data give a large one.

## Properties
### Procedure
Start with all models, $\mathcal M=\mathcal M_0$. Let $d_{ij,t}=L_{i,t}-L_{j,t}$ be the loss difference.
1. **Equivalence test**: test $H_0:E[d_{ij,t}]=0$ for all $i,j\in\mathcal M$ at level $\alpha$, with the range statistic
$$T_R=\max_{i,j\in\mathcal M}\frac{\lvert\bar d_{ij}\rvert}{\sqrt{\widehat{\operatorname{Var}}(\bar d_{ij})}}.$$
   Its distribution depends on the correlations between models, so it is obtained by a block bootstrap, which keeps the dependence in time.
2. If $H_0$ is not rejected, stop: $\widehat{\mathcal M}=\mathcal M$.
3. If it is rejected, **eliminate** the model with the worst standardised loss and go back to step 1.

### MCS p-values
The p-value of a model is the largest p-value of the equivalence tests up to its elimination. A model belongs to the $1-\alpha$ set if its p-value is at least $\alpha$. The last model has p-value 1 by convention.

### Why not pairwise tests
Pairwise [[Diebold-Mariano Test|Diebold-Mariano tests]] against a chosen benchmark depend on the benchmark, and their errors accumulate. The MCS needs no benchmark and controls the error for the whole sequence.

### Loss functions for volatility
The true variance is not observed, so a proxy $\hat\sigma^2$ replaces it. Patton shows that some losses rank forecasts correctly even with a noisy unbiased proxy, among them the squared error and
$$\mathrm{QLIKE}(\hat\sigma^2,h)=\ln h+\frac{\hat\sigma^2}{h}.$$

## Examples
Variance forecasts for the FTSE 100 on the last 1,000 days of the class data, QLIKE loss, 10% level, block bootstrap with block length 20 (`arch` package in Python). GARCH-type models are re-estimated every 50 days and log-HAR daily.

| Model | p-value, proxy $r_t^2$ | p-value, proxy $RV_t$ |
|---|---|---|
| ARCH(1) | 0.069 (out) | 0.002 (out) |
| [[GARCH Model]] | 0.554 | 0.030 (out) |
| [[GJR-GARCH Model]] | 0.554 | 0.470 |
| [[HAR Model]] in logs | 1.000 | 1.000 |

The precise proxy separates the models better: the set shrinks from three to two. One caution is that realized variance excludes the overnight move, so the comparison in the last column favours the model fitted on $RV$ itself.

## See also
[[Diebold-Mariano Test]], [[Forecast Accuracy Measures]], [[Confidence Interval]], [[Realized Volatility]], [[Information Criteria (AIC and BIC)]]
