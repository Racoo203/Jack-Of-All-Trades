---
title: "Exponential Smoothing"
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
**Exponential smoothing** forecasts with a weighted average of *all* past values with exponentially decaying weight, computed recursively:
$$
F_{t+1} = \alpha Y_t + (1-\alpha)F_t, \qquad 0\le\alpha\le1
$$
$F_{t+1}$ is the forecast for period $t+1$, $Y_t$ the actual value at $t$, $F_t$ the previous forecast, and $\alpha$ the smoothing constant (larger $\alpha$ weights recent observations more heavily and makes the forecast more reactive; smaller $\alpha$ smooths more and reacts more slowly). The value of $\alpha$ is typically chosen by trying several candidates and picking the one that minimizes CME.

## Properties
It is the member of the [[Smoothing Forecasting Methods|smoothing family]] that uses the whole history, and like the rest of that family it assumes a constant mean, so it suits [[Stationarity|stationary]] series. $\alpha$ is tuned with the [[Forecast Accuracy Measures]].

## Examples
On the 12-week gasoline-sales series in [[Smoothing Forecasting Methods]], $\alpha=0.2$ and $\alpha=0.3$ do not beat the historical-average method's CME.

## See also
[[Smoothing Forecasting Methods]], [[Forecast Accuracy Measures]], [[Time Series]]
