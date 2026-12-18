---
title: "SARIMA Model"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Semana 7 - Atipicos, ARIMA, SARIMA y AIC-BIC"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): semana-07 slides, notebook N4, propuesta section 7; Box, Jenkins, Reinsel and Ljung, Time Series Analysis: Forecasting and Control"
tags: [models-tda, time-series, forecasting, seasonality]
---

## Definition
A **seasonal ARIMA** model, SARIMA$(p,d,q)(P,D,Q)_s$, extends the [[ARIMA Model|ARIMA model]] with polynomials in $B^s$ for a season of length $s$ (12 for monthly data, 4 for quarterly):
$$
\Phi(B^s)\,\phi(B)\,(1-B)^d(1-B^s)^D\,y_t=c+\Theta(B^s)\,\theta(B)\,\varepsilon_t ,
$$
with seasonal AR polynomial $\Phi(B^s)=1-\Phi_1B^s-\dots-\Phi_PB^{Ps}$ and seasonal MA polynomial $\Theta(B^s)=1+\Theta_1B^s+\dots+\Theta_QB^{Qs}$. The operator $1-B^s$ is the seasonal difference $y_t-y_{t-s}$. The model is multiplicative: the seasonal and non-seasonal parts multiply, which creates interaction terms at lags such as $s\pm1$.

## Properties
### Identification
After differencing, seasonal structure shows in the [[Autocorrelation Function|ACF and PACF]] at multiples of $s$: a seasonal MA(1) gives an ACF spike at lag $s$ only, and a seasonal AR(1) gives a PACF spike at $s$ with ACF decaying across $s,2s,3s,\dots$. One seasonal difference ($D=1$) is usually enough; $D>1$ is almost never needed.

### Exogenous regressors
`statsmodels`' `SARIMAX(endog, exog, order, seasonal_order)` adds regressors (holidays, intervention dummies for [[Time Series Outlier Detection|outliers]], a leading indicator found with the [[Cross-Correlation Function|CCF]]) with SARIMA errors. It accepts missing values in `endog`.

<!-- ADDED: canonical, not in course sources -->
### The airline model
SARIMA$(0,1,1)(0,1,1)_{12}$, usually fitted to $\log y_t$, is
$$
(1-B)(1-B^{12})\log y_t=(1+\theta B)(1+\Theta B^{12})\varepsilon_t .
$$
Expanding the right side gives MA terms at lags 1, 12 and 13 with the lag-13 coefficient fixed at $\theta\Theta$. It has only two parameters and is a strong default for monthly series with trend and multiplicative seasonality (the log turns multiplicative seasonality into additive seasonality). The course uses it as the SARIMA reference in the week-8 benchmark.

## Examples
Fitting the airline model to the logged monthly airline passengers series (1949-1960, 144 months) gives $\hat\theta=-0.402$ and $\hat\Theta=-0.557$, the classic Box-Jenkins estimates. The [[Ljung-Box Test]] on the residuals gives $p=0.75$ at lag 12 and $p=0.48$ at lag 24, so no remaining autocorrelation. Refitted without the last 24 months, its back-transformed forecast has MAE $39.4$ passengers (MAPE $8.5\%$) on those months, against $71.2$ for the seasonal naive forecast. In a grid over non-seasonal $(p,1,q)$ with the seasonal part fixed, $(0,1,1)$ has the lowest AIC and BIC.

## See also
[[ARIMA Model]], [[Time Series - Trend and Seasonal Decomposition]], [[Holt-Winters Method]], [[Ljung-Box Test]], [[Information Criteria (AIC and BIC)]], [[Forecast Accuracy Measures]]
