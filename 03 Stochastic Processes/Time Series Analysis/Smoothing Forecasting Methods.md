---
title: "Smoothing Forecasting Methods"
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
The smoothing family forecasts the next value of a [[Stationarity|stationary]] [[Time Series|time series]] by averaging past observations in different ways:
- **Most-recent-value method.** Forecast for period $t+1$ is simply the observed value at period $t$. Simple but typically inaccurate (highest CME/EPAM of the methods compared below).
- **Historical average method.** Forecast for period $t+1$ is the average of all observed values up through period $t$. A good baseline specifically for *stationary* series (no trend to average away).
- **Moving average.** Forecast for period $t+1$ is the average of the $k$ most recent observations (e.g. $k=3$): $\hat y_{t+1} = \frac{1}{k}(y_{t-k+1}+\cdots+y_t)$. Smooths short-term noise; the choice of window $k$ is typically tuned by trial and error to minimize CME/EPAM.
- **Weighted moving average.** As above, but with unequal weights on the $k$ most recent observations — typically decreasing weight for older observations, e.g. weights $1/6,2/6,3/6$ for the three most recent points (most weight on the most recent).
- **Exponential smoothing.** Weights *all* past values with exponentially decaying weights; see [[Exponential Smoothing]].

Methods are compared with the [[Forecast Accuracy Measures]] (CME/MSE and EPAM/MAPE).

## Properties
### When not to use them
When the mean itself drifts with time (see [[Time Series - Trend and Seasonal Decomposition]] for the full non-stationary case), linear or non-linear trend regression is used instead of the smoothing methods above, since averaging methods implicitly assume a constant mean.

## Examples
**Gasoline sales, 12 weeks** (17, 21, 19, 23, 18, 16, 20, 18, 22, 20, 15, 22 thousand gallons): visually flat, no trend — judged stationary. Comparing methods by CME/EPAM:

| Method | CME | EPAM |
|---|---|---|
| Most recent value | 16.27 | 19.24% |
| Historical average | 8.10 | 12.85% |
| Moving average ($k=3$) | 10.22 | 14.36% |

The historical average method gives the best fit here — consistent with the guidance above that it is well-suited to stationary series specifically. Exponential smoothing is then tried with $\alpha=0.2$ and $\alpha=0.3$; in this particular dataset neither beats the historical-average method's CME, illustrating that no single method dominates and the choice must be validated empirically per series.

## See also
[[Exponential Smoothing]], [[Forecast Accuracy Measures]], [[Time Series - Trend and Seasonal Decomposition]], [[Moving Average Process]]
