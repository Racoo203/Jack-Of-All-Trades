---
title: "Ljung-Box Test"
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
tags: [models-tda, time-series, hypothesis-testing]
---

## Definition
The **Ljung-Box test** checks whether a series, usually the residuals of a fitted model, has no autocorrelation up to lag $h$. With $\hat\rho_k$ the sample [[Autocorrelation Function|autocorrelations]] of $n$ observations, the statistic is
$$
Q=n(n+2)\sum_{k=1}^{h}\frac{\hat\rho_k^2}{n-k}.
$$
Under $H_0:\rho_1=\dots=\rho_h=0$ ([[White Noise|white noise]]), $Q$ is approximately $\chi^2_{h}$. For residuals of a fitted ARMA$(p,q)$ model, use $\chi^2_{h-p-q}$ instead (`model_df=p+q` in `acorr_ljungbox`). A small [[P-value|p-value]] means autocorrelation is left in the residuals: the model has missed structure.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Where the distribution comes from
For white noise, the $\sqrt n\,\hat\rho_k$ are asymptotically independent $N(0,1)$, so $n\sum_{k=1}^h\hat\rho_k^2$ (the Box-Pierce statistic) is approximately $\chi^2_h$ ([[Chi-square distribution]]). In small samples $\operatorname{Var}(\hat\rho_k)\approx (n-k)/(n(n+2))$ rather than $1/n$; weighting each term by the reciprocal of that variance gives the Ljung-Box form, whose distribution is closer to $\chi^2_h$. Each fitted ARMA parameter uses up one degree of freedom.

### Choosing $h$
Too small an $h$ misses seasonal autocorrelation; too large dilutes the power. Common choices are $h=10$ for non-seasonal data and $h=2s$ (24 for monthly) for seasonal data. The course checks lags 12 and 24.

### Role in Box-Jenkins
It is the formal step of the diagnostic stage of the [[ARIMA Model|Box-Jenkins cycle]], used alongside residual plots and a normality check. Failing to reject does not prove the model is right, only that no linear autocorrelation is detected at those lags.

## Examples
Simulated, $n=300$: for white noise, $Q(10)=5.65$ with $p=0.84$ (do not reject); for an AR(1) with $\phi=0.6$, $Q(10)=203.9$ with $p<0.001$ (reject). For the residuals of the airline model fitted to log airline passengers, $p=0.75$ at lag 12 and $0.48$ at lag 24 ([[SARIMA Model]]).

## See also
[[Autocorrelation Function]], [[White Noise]], [[ARIMA Model]], [[SARIMA Model]], [[Chi-square distribution]], [[Residual Analysis]]
