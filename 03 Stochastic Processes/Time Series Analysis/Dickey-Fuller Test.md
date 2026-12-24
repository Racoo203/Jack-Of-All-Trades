---
title: "Dickey-Fuller Test"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "MA2003B"
course_name: "Multivariate Data Analysis"
course_unit: "Módulo I, Unit 6 - Series de Tiempo"
level: BSc
status: drafted
confidence: 0
source: mixed
tags: [multivariate-data-analysis, time-series, hypothesis-testing]
---
## Definition
The **Dickey–Fuller test** checks whether a [[Time Series|time series]] is stationary. In this course, a time series is **stationary** if it has no trend and its statistical properties do not depend on time:
$$
E(x_t) = \mu \ (\text{constant mean}), \qquad \operatorname{Var}(x_t)=\sigma^2\ (\text{constant variance}), \qquad \operatorname{Cov}(x_t,x_{t+k})=V_k\ (\text{depends only on the lag } k,\text{ not on }t)
$$

It is a unit-root test: $H_0$: the series is *not* stationary (has a unit root) vs. $H_1$: the series is stationary.

## Properties
A unit root is the boundary case of the characteristic-root criterion for AR models; see [[Stationarity]] (section *Unit roots*). Failing to reject $H_0$ suggests modelling the trend first (see [[Time Series - Trend and Seasonal Decomposition]]).

<!-- ADDED: canonical, not in course sources -->
### Test regression and the augmented version (MA3001B)
The test is built on $\Delta y_t=\delta y_{t-1}+\varepsilon_t$ with $\delta=\phi-1$ for an AR(1) $y_t=\phi y_{t-1}+\varepsilon_t$. A unit root is $\phi=1$, that is $H_0:\delta=0$, against $H_1:\delta<0$. The **augmented Dickey-Fuller** (ADF) test adds lagged differences to absorb autocorrelation in the errors, and optionally a constant and a trend:
$$
\Delta y_t=\alpha+\beta t+\delta y_{t-1}+\sum_{j=1}^{p}\gamma_j\,\Delta y_{t-j}+\varepsilon_t .
$$
The statistic is the usual $t$-ratio $\hat\delta/\operatorname{se}(\hat\delta)$, but under $H_0$ it does not follow a $t$ distribution: its limiting (Dickey-Fuller) distribution is shifted to the left, and the critical values depend on which deterministic terms are included (`regression='n'`, `'c'`, `'ct'` in `adfuller`). The number of lags $p$ is usually chosen by [[Information Criteria (AIC and BIC)|AIC]] (`autolag='AIC'`).

### Pairing with KPSS (MA3001B)
Because ADF's null is the unit root, failing to reject is weak evidence of non-stationarity, especially in short samples. The course therefore reads ADF together with the [[KPSS Test]], whose null is stationarity; the four-case decision table is in that note. Monthly CO2: the level gives ADF $p=0.999$, the first difference gives $p<0.001$.

## See also
[[Stationarity]], [[Weak Stationarity]], [[Autoregressive Process]], [[Time Series]], [[KPSS Test]], [[ARIMA Model]], [[Random Walk]], [[Classical Hypothesis Testing]]
