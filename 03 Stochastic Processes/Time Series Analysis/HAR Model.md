---
title: "HAR Model"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 4 - Risk and Uncertainty"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 4 R script and FTSE 100 data (2000-2021); Corsi (2009), A simple approximate long-memory model of realized volatility"
tags: [big-data-in-finance, time-series-analysis, time-series, volatility, forecasting]
---
## Definition
The **heterogeneous autoregressive (HAR)** model forecasts [[Realized Volatility|realized variance]] from its averages over the last day, week and month:
$$RV_{t+1}=\beta_0+\beta_dRV_t+\beta_wRV_t^{(5)}+\beta_mRV_t^{(22)}+\varepsilon_{t+1},\qquad RV_t^{(h)}=\frac1h\sum_{j=0}^{h-1}RV_{t-j}.$$
The version in logarithms replaces each term by its log.

## Properties
### It is a restricted AR(22)
Collecting the coefficient of each lag, with lag 1 meaning day $t$:
$$\phi_1=\beta_d+\frac{\beta_w}5+\frac{\beta_m}{22},\qquad\phi_2=\dots=\phi_5=\frac{\beta_w}5+\frac{\beta_m}{22},\qquad\phi_6=\dots=\phi_{22}=\frac{\beta_m}{22}.$$
Three parameters replace 22. The autocorrelation decays slowly, which imitates long memory without a fractional model. When all the coefficients are non-negative, the process is stationary if and only if $\beta_d+\beta_w+\beta_m<1$, since this is the sum of the $\phi_j$ (see [[Autoregressive Process]]).

### Interpretation
The three terms stand for traders with different horizons: daily, weekly and monthly. This is the "heterogeneous market" idea behind the name.

### Estimation
Ordinary least squares ([[Multiple Linear Regression]]), since the regressors are observed. The errors are heteroskedastic and may be autocorrelated, so Newey-West standard errors are used.

### Levels or logs
Logs guarantee positive forecasts and reduce the weight of extreme days. To return to levels when $\ln RV_{t+1}\mid\mathcal F_t\sim N(m_t,s^2)$, use $\exp(m_t+s^2/2)$. The value $\exp(m_t)$ is the median and underestimates the mean.

## Examples
FTSE 100 realized variance, 2000-2021, full sample, Newey-West $t$-statistics (22 lags) in parentheses:

| | $\beta_0$ | $\beta_d$ | $\beta_w$ | $\beta_m$ | $R^2$ |
|---|---|---|---|---|---|
| Levels | 0.199 (5.3) | 0.114 (2.3) | 0.575 (5.2) | 0.145 (2.1) | 0.36 |
| Logs | $-0.128$ ($-11.5$) | 0.276 (14.7) | 0.395 (13.9) | 0.253 (9.7) | 0.65 |

The two $R^2$ values refer to different dependent variables and cannot be compared. In logs the sum of the slopes is $0.924$: stationary but very persistent.

**Out of sample** (last 1,000 days, coefficients re-estimated every day on all past data): the RMSE for $\ln RV$ is $0.695$ for HAR and $0.760$ for an AR(1).

## See also
[[Realized Volatility]], [[GARCH Model]], [[Autoregressive Process]], [[Multiple Linear Regression]], [[Diebold-Mariano Test]], [[Time Series Cross-Validation]]
