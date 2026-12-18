---
title: "Holt-Winters Method"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Semana 8 - Suavizado exponencial y benchmark"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): semana-08 slides, notebook N5, propuesta section 8; Hyndman and Athanasopoulos, Forecasting: Principles and Practice"
tags: [models-tda, time-series, forecasting, exponential-smoothing]
---

## Definition
The **Holt-Winters method** extends [[Exponential Smoothing|simple exponential smoothing]] with a trend (Holt) and a seasonal component (Winters). The additive version with season length $m$ updates a level $\ell_t$, a slope $b_t$ and seasonal indices $s_t$:
$$
\begin{aligned}
\ell_t&=\alpha\,(y_t-s_{t-m})+(1-\alpha)(\ell_{t-1}+b_{t-1})\\
b_t&=\beta\,(\ell_t-\ell_{t-1})+(1-\beta)\,b_{t-1}\\
s_t&=\gamma\,(y_t-\ell_{t-1}-b_{t-1})+(1-\gamma)\,s_{t-m}\\
\hat y_{t+h\mid t}&=\ell_t+h\,b_t+s_{t+h-m(k+1)},\qquad k=\lfloor (h-1)/m\rfloor ,
\end{aligned}
$$
with smoothing parameters $\alpha,\beta,\gamma\in[0,1]$. Each update is a weighted average of a new estimate and the previous one. In the **multiplicative** version the season multiplies instead: $y_t/s_{t-m}$ replaces $y_t-s_{t-m}$, and the forecast is $(\ell_t+hb_t)\,s_{t+h-m(k+1)}$. Use multiplicative seasonality when the seasonal amplitude grows with the level, the same criterion as for [[Time Series - Trend and Seasonal Decomposition|decomposition]].

## Properties
### The family
| Method | Components | Parameters |
|---|---|---|
| Simple exponential smoothing | level | $\alpha$ |
| Holt | level + trend | $\alpha,\beta$ |
| Holt-Winters | level + trend + season | $\alpha,\beta,\gamma$ |
| Damped variants | trend multiplied by $\phi<1$ | $+\,\phi$ |

### Damped trend
Holt's linear forecasts extrapolate the slope forever, which tends to over-forecast at long horizons. The damped version replaces $h\,b_t$ by $(\phi+\phi^2+\dots+\phi^h)\,b_t$ with $0<\phi<1$.
<!-- ADDED: canonical, not in course sources -->
Since $\sum_{j=1}^{h}\phi^j\to\phi/(1-\phi)$, the forecasts approach the flat line $\ell_t+\frac{\phi}{1-\phi}b_t$ instead of growing without bound.

### Estimation and state-space form
The parameters and initial states are chosen to minimise the in-sample one-step squared errors (`initialization_method='estimated'`). The ETS state-space models (`ETSModel`) give the same point forecasts with a likelihood, so they also provide AIC and prediction intervals. Updating with a new observation is a few arithmetic operations, which makes the method cheap to run in production.

### Relation to ARIMA
<!-- ADDED: canonical, not in course sources -->
Simple exponential smoothing equals [[ARIMA Model|ARIMA(0,1,1)]], and additive Holt equals ARIMA(0,2,2). Additive Holt-Winters corresponds to a restricted seasonal ARIMA. The multiplicative versions are nonlinear and have no ARIMA equivalent.

## Examples
Airline passengers on the original scale (monthly, 1949-1960), holding out the last 24 months: multiplicative Holt-Winters with damped additive trend estimates $\alpha=0.37$, $\beta=0.03$, $\gamma=0.63$, $\phi=0.995$. Its 24-month forecast has MAE $36.5$ passengers, against $39.4$ for the airline [[SARIMA Model]] and $71.2$ for the seasonal naive forecast. The course's week-8 benchmark compares seasonal naive, SARIMA, Holt-Winters, [[Long Short-Term Memory|LSTM]] and [[Transformer]] from 5 forecast origins ([[Time Series Cross-Validation]]); on smooth seasonal series the statistical models usually match or beat the networks.

## See also
[[Exponential Smoothing]], [[Smoothing Forecasting Methods]], [[SARIMA Model]], [[Forecast Accuracy Measures]], [[Time Series Cross-Validation]]
