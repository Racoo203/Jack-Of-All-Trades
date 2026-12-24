---
title: "Forecast Accuracy Measures"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "MA2003B"
course_name: "Multivariate Data Analysis"
course_unit: "Módulo I, Unit 6 - Series de Tiempo"
level: BSc
status: drafted
confidence: 0
source: mixed
tags: [multivariate-data-analysis, time-series, forecasting]
---
## Definition
Forecast error is $e_t = \text{actual value} - \text{forecast}$. Two standard summary measures:
$$
\text{CME (MSE)} = \frac{1}{n}\sum_t e_t^2 \qquad\qquad \text{EPAM (MAPE)} = \frac{1}{n}\sum_t \left|\frac{e_t}{\text{actual}_t}\right|\times 100\%
$$
CME (cuadrado medio del error, mean squared error) depends on the scale of the data, so it is only meaningful for comparing forecasts of the *same* series; EPAM (error porcentual absoluto medio, mean absolute percentage error) is scale-free and comparable across series.

## Properties
Both measures are used to tune and compare forecasting methods: the window $k$ of a moving average and the constant $\alpha$ of [[Exponential Smoothing]] are chosen to minimise CME. See [[Smoothing Forecasting Methods]] for a worked comparison.

### MAE, RMSE and MASE (MA3001B)
With forecast errors $e_t=y_t-\hat y_t$ over a test horizon of $h$ steps:
$$
\mathrm{MAE}=\frac1h\sum\lvert e_t\rvert,\qquad \mathrm{RMSE}=\sqrt{\frac1h\sum e_t^2},\qquad \mathrm{MASE}=\frac{\frac1h\sum_{j=1}^{h}\lvert y_{T+j}-\hat y_{T+j}\rvert}{\frac1{T-m}\sum_{t=m+1}^{T}\lvert y_t-y_{t-m}\rvert}.
$$
MAE and RMSE are in the units of the series; RMSE weights large errors more heavily and is never smaller than MAE. MAPE is undefined or unstable when values are near zero. **MASE** (Hyndman and Koehler) divides by the in-sample MAE of the seasonal naive forecast $\hat y_t=y_{t-m}$, so it is scale-free, and $\mathrm{MASE}<1$ means the method beats that in-sample benchmark.

### Baselines (MA3001B)
Every model is compared with the naive forecast $\hat y_{t+1}=y_t$ (the "most recent value" method of [[Smoothing Forecasting Methods]]) or the seasonal naive forecast, under a chronological split ([[Time Series Cross-Validation]]). Errors are computed on the original scale, after inverting any differencing or log transform.

<!-- ADDED: canonical, not in course sources -->
### Example (MA3001B)
Airline passengers, last 24 months held out. The denominator, the in-sample MAE of the seasonal naive forecast, is $28.57$. The airline [[SARIMA Model]] has test MAE $39.4$, so $\mathrm{MASE}=1.38$; the seasonal naive forecast has MAE $71.2$ and $\mathrm{MASE}=2.49$. Both exceed 1 because the test years grow faster than the training years, but SARIMA clearly beats the naive benchmark.

## See also
[[Smoothing Forecasting Methods]], [[Exponential Smoothing]], [[Time Series]], [[Prediction]], [[Time Series Cross-Validation]], [[Holt-Winters Method]], [[SARIMA Model]], [[Diebold-Mariano Test]], [[Model Confidence Set]]
