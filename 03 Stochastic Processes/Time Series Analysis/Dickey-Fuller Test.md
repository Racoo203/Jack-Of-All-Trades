---
title: "Dickey-Fuller Test"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "MA2003B"
course_name: "Multivariate Data Analysis"
course_unit: "Módulo I, Unit 6 - Series de Tiempo"
level: BSc
status: drafted
confidence: 0
tags: [multivariate-data-analysis, time-series, hypothesis-testing]
---
## Definition
The **Dickey–Fuller test** checks whether a [[Time Series|time series]] is stationary. In this course, a time series is **stationary** if it has no trend and its statistical properties do not depend on time:
$$
E(x_t) = \mu \ (\text{constant mean}), \qquad \operatorname{Var}(x_t)=\sigma^2\ (\text{constant variance}), \qquad \operatorname{Cov}(x_t,x_{t+k})=V_k\ (\text{depends only on the lag } k,\text{ not on }t)
$$

It is a unit-root test: $H_0$: the series is *not* stationary (has a unit root) vs. $H_1$: the series is stationary.

## Properties
A unit root is the boundary case of the characteristic-root criterion for AR models; see [[Stationarity]] (section *Unit roots*). Failing to reject $H_0$ suggests modelling the trend first (see [[Time Series - Trend and Seasonal Decomposition]]).

## See also
[[Stationarity]], [[Weak Stationarity]], [[Autoregressive Process]], [[Time Series]]
