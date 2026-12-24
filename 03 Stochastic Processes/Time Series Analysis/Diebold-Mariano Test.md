---
title: "Diebold-Mariano Test"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 3 - Predictive Analytics"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 3 readings; Diebold and Mariano (1995), Comparing predictive accuracy; Harvey, Leybourne and Newbold (1997)"
tags: [big-data-in-finance, time-series-analysis, time-series, forecasting, hypothesis-testing]
---
## Definition
The **Diebold-Mariano (DM) test** checks whether two forecasts of the same series differ in accuracy by more than chance. Let $e_{1t},e_{2t}$ be the forecast errors, $L$ a loss function (for example $e^2$ or $\lvert e\rvert$), and
$$d_t=L(e_{1t})-L(e_{2t}).$$
The null hypothesis is equal expected loss, $H_0:E[d_t]=0$.

## Properties
### Statistic
If $d_t$ is covariance stationary with short memory and autocovariances $\gamma_k$, then $\sqrt n(\bar d-E[d_t])\to N\big(0,\sum_{k}\gamma_k\big)$, so
$$DM=\frac{\bar d}{\sqrt{\hat V/n}},\qquad\hat V=\hat\gamma_0+2\sum_{k=1}^{K}w_k\hat\gamma_k,$$
which is approximately $N(0,1)$ under $H_0$. Optimal $h$-step forecast errors are autocorrelated up to lag $h-1$, so the original version takes $K=h-1$ and $w_k=1$. Weights that decrease with $k$ (Newey-West) keep $\hat V$ non-negative. A positive value means that forecast 1 has the larger loss.

### Small samples
Harvey, Leybourne and Newbold multiply by
$$\sqrt{\frac{n+1-2h+h(h-1)/n}{n}}$$
and compare with a [[Student's t distribution]] with $n-1$ degrees of freedom.

### What it does not require, and what it does
- The errors may be non-normal, have non-zero mean, and be correlated with each other. Only $d_t$ matters.
- $d_t$ must be stationary. A break in the middle of the sample invalidates the test.
- The test compares *forecasts*. If one model **nests** the other and the parameters are estimated on an expanding window, the errors become identical in the limit under $H_0$, and the normal approximation fails. The Clark-West adjustment or a rolling window is used instead.

### Several models
Testing many pairs leads to false discoveries. The [[Model Confidence Set]] handles a whole collection.

## Examples
**FTSE 100 returns**, last 1,000 days, squared loss. The recursive mean has RMSE $1.1340$ and a recursive AR(1) has $1.1330$. $DM=0.50$: no evidence that the AR(1) is better.

**FTSE 100 log realized variance**, same period. RMSE $0.695$ for the [[HAR Model]] and $0.760$ for an AR(1). $DM=6.07$ in favour of HAR (Newey-West with 5 lags). The AR(1) is nested in HAR, so the $N(0,1)$ reference is only approximate, but the difference is far too large to be explained by this.

## See also
[[Model Confidence Set]], [[Forecast Accuracy Measures]], [[Time Series Cross-Validation]], [[Classical Hypothesis Testing]], [[Stationarity]]
