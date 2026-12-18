---
title: "ARIMA Model"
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
tags: [models-tda, time-series, forecasting]
---

## Definition
With the backshift operator $B$ ($By_t=y_{t-1}$), a series $y_t$ follows an **ARIMA**$(p,d,q)$ model if its $d$-th difference is a stationary, invertible [[ARMA Process|ARMA]]$(p,q)$ process:
$$
\phi(B)\,(1-B)^d\,y_t=c+\theta(B)\,\varepsilon_t,
$$
with $\phi(B)=1-\phi_1B-\dots-\phi_pB^p$ (roots outside the unit circle), $\theta(B)=1+\theta_1B+\dots+\theta_qB^q$, and $\varepsilon_t$ [[White Noise|white noise]]. "Integrated" refers to the $d$ unit roots: the AR polynomial of $y_t$ itself is $\phi(B)(1-B)^d$, which has $d$ roots at $z=1$. Special cases: AR($p$) is ARIMA$(p,0,0)$ ([[Autoregressive Process]]), MA($q$) is ARIMA$(0,0,q)$ ([[Moving Average Process]]), and a [[Random Walk|random walk]] is ARIMA$(0,1,0)$.

## Properties
### Box-Jenkins cycle
1. **Identify.** Choose $d$ with unit-root tests ([[Dickey-Fuller Test]], [[KPSS Test]]) and plots, usually $d\le 2$. Read candidate $p$ and $q$ from the [[Autocorrelation Function|ACF and PACF]] of the differenced series (AR($p$): PACF cuts off after $p$; MA($q$): ACF cuts off after $q$).
2. **Estimate** the coefficients by [[Maximum Likelihood Estimate|maximum likelihood]] (state-space form, as in `SARIMAX`).
3. **Diagnose.** Residuals should look like white noise: no autocorrelation ([[Ljung-Box Test]]) and roughly normal. If not, go back to step 1.
4. **Forecast** with prediction intervals.
Among candidates that pass the diagnostics, compare [[Information Criteria (AIC and BIC)|AIC/BIC]], but only between models fitted to the same data with the same $d$ (differencing changes the data the likelihood is computed on).

### The constant and $d$
With $d=1$, a nonzero $c$ adds a linear drift to the forecasts; with $d=2$ it adds a quadratic trend. This is why software often drops the constant by default when $d\ge 2$.

### Forecasts and intervals
<!-- ADDED: canonical, not in course sources -->
Write the model as an infinite MA in the innovations, $y_{T+h}=\hat y_{T+h\mid T}+\sum_{j=0}^{h-1}\psi_j\varepsilon_{T+h-j}$ with $\psi_0=1$. Then the $h$-step forecast error variance is $\sigma^2\sum_{j=0}^{h-1}\psi_j^2$. For $d\ge 1$ the $\psi_j$ do not decay to zero, so the prediction intervals keep widening with the horizon, unlike a stationary ARMA whose intervals converge to the unconditional variance. A neural forecaster such as an [[Long Short-Term Memory|LSTM]] gives no intervals by default, which is the week-7 motivation.

<!-- ADDED: canonical, not in course sources -->
### ARIMA(0,1,1) is simple exponential smoothing
For $y_t-y_{t-1}=\varepsilon_t+\theta\varepsilon_{t-1}$ the one-step forecast satisfies $\hat y_{t+1}=y_t+\theta\varepsilon_t=\hat y_t+(1+\theta)\varepsilon_t$, using $y_t=\hat y_t+\varepsilon_t$. This is [[Exponential Smoothing|simple exponential smoothing]] $\hat y_{t+1}=\hat y_t+\alpha(y_t-\hat y_t)$ with $\alpha=1+\theta$.

## Examples
The course's week-7 exercise fixes $d=D=1$ for monthly CO2 and searches $p,q\in\{0,1,2\}$, $P,Q\in\{0,1\}$ with a seasonal period of 12 ([[SARIMA Model]]), ranks the fits by BIC, checks Ljung-Box on the residuals of the best model, and evaluates a 24-month forecast with its 95% interval on a held-out final stretch. A typical student mistake is comparing AIC across models with different $d$.

## See also
[[SARIMA Model]], [[ARMA Process]], [[Autoregressive Process]], [[Moving Average Process]], [[Ljung-Box Test]], [[Information Criteria (AIC and BIC)]], [[Invertibility]], [[Prediction]]
