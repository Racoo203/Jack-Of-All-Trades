---
title: "KPSS Test"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Semana 5 - Estacionariedad y descomposicion"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): semana-05 slides, notebook N2, propuesta section 5"
tags: [models-tda, time-series, hypothesis-testing]
---

## Definition
The **KPSS test** (Kwiatkowski, Phillips, Schmidt and Shin) tests the null hypothesis that a [[Time Series|series]] is stationary, around a constant level or around a deterministic linear trend, against the alternative of a unit root. Write
$$
y_t=\xi t+r_t+\varepsilon_t,\qquad r_t=r_{t-1}+u_t,\quad u_t\sim\text{iid}(0,\sigma_u^2),
$$
with $\varepsilon_t$ stationary. The null is $H_0:\sigma_u^2=0$ (the random-walk component is constant). Regress $y_t$ on a constant (level version, `regression='c'`) or on a constant and $t$ (trend version, `'ct'`), keep the residuals $e_t$, form the partial sums $S_t=\sum_{s\le t}e_s$, and compute
$$
\eta=\frac{1}{T^2\,\hat\sigma^2_{\text{LR}}}\sum_{t=1}^{T}S_t^2,
$$
where $\hat\sigma^2_{\text{LR}}$ is a long-run (autocorrelation-robust, Newey-West) variance estimate of $e_t$. Large $\eta$ rejects stationarity.

## Properties
### Intuition for the statistic
Under $H_0$ the residuals are stationary, so their partial sums $S_t$ wander like a scaled Brownian bridge of order $\sqrt T$, and $\eta$ has a non-standard but fixed limiting distribution. Under a unit root the residuals themselves are non-stationary, $S_t$ grows like $T^{3/2}$, and $\eta\to\infty$. Critical values come from tables (5% level: about $0.463$ for the level version, $0.146$ for the trend version). In `statsmodels` the reported p-value is interpolated from those tables and truncated to $[0.01,0.10]$.

### Use together with the ADF test
The [[Dickey-Fuller Test|augmented Dickey-Fuller test]] has the opposite null (unit root), so the two are read together:
| ADF ($H_0$: unit root) | KPSS ($H_0$: stationary) | Reading |
|---|---|---|
| rejects | does not reject | stationary |
| does not reject | rejects | unit root: difference the series |
| rejects | rejects | probably stationary around a trend: detrend (try the `'ct'` versions) |
| does not reject | does not reject | little evidence: rely on plots and more data |

### Practical cautions
Over-differencing a stationary series introduces a non-invertible MA component; its sign is a strongly negative lag-1 autocorrelation in the differenced series. Both tests have low power in short samples, and level shifts or outliers can make KPSS reject spuriously (see [[Time Series Outlier Detection]]).

## Examples
On the monthly Mauna Loa CO2 series (526 months): the level gives ADF $p=0.999$ and KPSS $p=0.01$ (unit root, difference it); the first difference gives ADF $p<0.001$ and KPSS $p=0.10$ (stationary). A simulated series $y_t=0.05t+\varepsilon_t$ gives ADF $p=0.94$ and KPSS $p=0.01$ with the level versions, but ADF $p<0.001$ and KPSS $p=0.10$ with the trend versions: it is trend-stationary, and the fix is detrending rather than differencing.

## See also
[[Dickey-Fuller Test]], [[Stationarity]], [[Weak Stationarity]], [[Random Walk]], [[Time Series - Trend and Seasonal Decomposition]], [[ARIMA Model]], [[P-value]]
