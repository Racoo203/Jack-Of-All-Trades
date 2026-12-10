---
title: "Time Series"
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
A **time series** is a sequence of observations of a (quantitative) variable collected at regular time intervals (daily, weekly, annually, etc.); visually, a curve that evolves over time. Applications span meteorology, telecommunications, economics, demography, marketing, geophysics, electronics, and astronomy, among others.

## Properties
### Components of a time series
Four basic sources of variation combine to give a series its overall (often erratic-looking) pattern:
- **Trend.** A gradual, consistent pattern of change — long-run variation.
- **Seasonal variation.** Recurs every year in the same months/periods, with roughly the same intensity.
- **Cyclical variation.** Recurs over periods longer than a year, driven by factors other than the calendar (e.g. business cycles).
- **Irregular variation.** Unpredictable, non-recurring fluctuation.

A series whose mean, variance and autocovariance do not change with time is [[Stationarity|stationary]] (tested with the [[Dickey-Fuller Test]]); one with trend or seasonality is handled by [[Time Series - Trend and Seasonal Decomposition]].

## See also
[[Stationarity]], [[Dickey-Fuller Test]], [[Autocorrelation Function]], [[Time Series - Trend and Seasonal Decomposition]], [[Smoothing Forecasting Methods]], [[Forecast Accuracy Measures]], [[Stochastic Process]]
