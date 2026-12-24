---
title: "Realized Volatility"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 4 - Risk and Uncertainty"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 4 R script, FTSE 100 data and readings; Andersen, Bollerslev, Diebold and Labys (2003), Modeling and forecasting realized volatility"
tags: [big-data-in-finance, time-series-analysis, time-series, volatility, high-frequency-data]
---
## Definition
The **realized variance** of day $t$ is the sum of squared intraday returns over $m$ equal intervals:
$$RV_t=\sum_{i=1}^mr_{t,i}^2.$$
**Realized volatility** is $\sqrt{RV_t}$ (some papers use the name for $RV_t$ itself). It is a measurement made after the day ends, not a model.

## Properties
### What it estimates
If the log price follows $dp_t=\mu_t\,dt+\sigma_t\,dW_t$, then as $m\to\infty$
$$RV_t\;\xrightarrow{P}\;\int_{t-1}^t\sigma_s^2\,ds,$$
the **integrated variance**. If the price also jumps, the sum of squared jumps is added; the general limit is the *quadratic variation*.

### Why more intervals help
Take constant $\sigma$ and zero drift. The $r_{t,i}\sim N(0,\sigma^2/m)$ are independent, so
$$E[RV_t]=\sigma^2,\qquad\operatorname{Var}(RV_t)=m\cdot\frac{2\sigma^4}{m^2}=\frac{2\sigma^4}{m}.$$
With $m=1$, the squared daily return, the standard deviation is $1.41\,\sigma^2$: unbiased but extremely noisy. With $m=78$ (five-minute returns over 6.5 hours) it is $0.16\,\sigma^2$.

### Why not use every tick
Observed prices contain noise from the [[Spread, Ask & bid price|bid-ask bounce]] and discreteness. Suppose the observed log price is $p+u$ with independent noise of variance $\eta^2$. Each return then carries extra variance $2\eta^2$, and
$$E[RV_t]=\sigma^2+2m\eta^2,$$
which grows without limit as $m$ increases. The common compromise is to sample every five minutes. Refined estimators (two-scale, realized kernels) use all the data and correct the bias.

### Use
- As an accurate proxy to evaluate variance forecasts, instead of $r_t^2$.
- As a series to model directly ([[HAR Model]]), or as a regressor in a [[GARCH Model]].
- $\ln RV_t$ is much closer to normal than $RV_t$, which has a long right tail.

### Overnight returns
Computed over trading hours, $RV$ omits the move between close and open. It is then smaller on average than the variance of close-to-close returns and is often rescaled.

## Examples
**Simulation.** Daily variance 1, noise $\eta=0.03$, 300 days of 23,400 seconds:

| Sampling | $m$ | Mean of $RV$ | $1+2m\eta^2$ | Std. dev. |
|---|---|---|---|---|
| 1 second | 23,400 | 43.09 | 43.12 | 0.50 |
| 5 seconds | 4,680 | 9.45 | 9.42 | 0.25 |
| 1 minute | 390 | 1.71 | 1.70 | 0.13 |
| 5 minutes | 78 | 1.14 | 1.14 | 0.19 |
| 15 minutes | 26 | 1.04 | 1.05 | 0.28 |

**FTSE 100, class data 2000-2021.** The mean of $RV$ is $1.20$ against a variance of daily returns of $1.33$ (in percent squared), a ratio of $0.91$. The autocorrelation of $\ln RV$ is $0.75$ at lag 1 and still $0.54$ at lag 20.

## See also
[[HAR Model]], [[GARCH Model]], [[Volatility (Financial)]], [[Tick Data]], [[Brownian motion]], [[Implied Volatility]]
