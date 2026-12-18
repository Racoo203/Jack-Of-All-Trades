---
title: "Cross-Correlation Function"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Semana 6 - ACF, PACF, correlacion cruzada y analisis espectral"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): semana-06 slides, notebook N3, propuesta section 6"
tags: [models-tda, time-series]
---

## Definition
For two jointly [[Weak Stationarity|weakly stationary]] series $x_t$ and $y_t$, the **cross-correlation function** (CCF) at lag $k$ is
$$
\rho_{xy}(k)=\frac{\operatorname{Cov}(x_{t+k},y_t)}{\sigma_x\sigma_y},\qquad k\in\mathbb Z,
$$
the correlation between $x$ at time $t+k$ and $y$ at time $t$. It generalises the [[Autocorrelation Function|autocorrelation function]] ($\rho_{xx}=\rho$) and is the normalised version of the [[Cross-moment function|cross-covariance]]. The sample CCF replaces moments by sample moments.

## Properties
### Lead and lag
If $\rho_{xy}(k)$ peaks at some $k>0$, then $y$ now is most correlated with $x$ $k$ steps later: $y$ **leads** $x$ by $k$ steps. Unlike the ACF, the CCF is not symmetric: $\rho_{xy}(k)=\rho_{yx}(-k)$, and in general $\rho_{xy}(k)\ne\rho_{xy}(-k)$.

### Significance band
If the two series are independent and at least one is white noise, the sample cross-correlations are approximately $N(0,1/n)$, so bars outside $\pm1.96/\sqrt n$ are significant at about 5%. If both series are autocorrelated this band is too narrow; the standard fix is **prewhitening**: fit an [[ARMA Process|ARMA]] model to $x$, apply the same filter to $y$, and compute the CCF of the two filtered series.

### Spurious correlation
Two independent series that both trend, or both contain a unit root, show large sample cross-correlations at every lag. Difference or detrend both series first ([[Dickey-Fuller Test]], [[KPSS Test]]).

### Software convention
`statsmodels.tsa.stattools.ccf(x, y)` returns $\hat\rho_{xy}(k)$ for $k=0,1,2,\dots$ only. To detect that a series $a$ leads $b$, call `ccf(b, a)` (follower first) and look for the peak. The course checks the convention with a deliberately shifted series before using it.

## Examples
Let $a_t$ be white noise and $b_t=a_{t-3}+0.1\,\eta_t$, so $a$ leads $b$ by 3 steps. With 500 simulated points, `ccf(b, a)` at lags 0-5 is $(0.02,0.01,0.04,0.99,0.04,0.01)$: the peak at $k=3$ recovers the lead. `ccf(a, b)` shows nothing at non-negative lags, because the relationship sits at negative lags in that order. In the course's macro example, quarterly GDP growth and the change in unemployment are both differenced first, and the CCF is read for a leading indicator.

## See also
[[Autocorrelation Function]], [[Cross-moment function]], [[Periodogram]], [[Time Series]], [[ARMA Process]]
