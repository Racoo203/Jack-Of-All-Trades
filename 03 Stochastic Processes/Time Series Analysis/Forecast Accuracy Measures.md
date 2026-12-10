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

## See also
[[Smoothing Forecasting Methods]], [[Exponential Smoothing]], [[Time Series]], [[Prediction]]
