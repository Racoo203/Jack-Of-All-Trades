---
title: Autocorrelation Function
domain: Stochastic Processes
course: "Time Series Analysis"
course_code: "MA319"
course_name: "Stochastic Processes"
level: MSc
status: seeding
confidence: 0
source: mixed
tags: [seeding]
---
## Definition
For a (weakly) [[Weak Stationarity|stationary]] [[Stochastic Process|process]] $\{y_t\}$ with [[Autocovariance function|autocovariance function]] $\gamma_s = \operatorname{cov}(y_t, y_{t-s})$, the **autocorrelation function** (ACF) at lag $s$ is
$$
\rho_s = \frac{\gamma_s}{\gamma_0} = \operatorname{corr}(y_t, y_{t-s}),
$$
the correlation between observations $s$ steps apart, normalized so that $\rho_0 = 1$ and $|\rho_s| \leq 1$.

The **partial autocorrelation function** (PACF), denoted $\beta_k$ (or $\phi_{kk}$), measures the correlation between $y_t$ and $y_{t-k}$ *after removing* the linear dependence explained by the intermediate observations $y_{t-1}, \dots, y_{t-k+1}$. Equivalently, $\beta_k$ is the coefficient of $y_{t-k}$ in the population linear regression of $y_t$ on $y_{t-1}, \dots, y_{t-k}$.

## Properties
### ACF/PACF as a diagnostic pair
The ACF and PACF have complementary "signatures" for the two basic linear models, used in practice to identify a model's order from a sample plot:
- For an [[Moving Average Process|$\mathrm{MA}(q)$]] process: the ACF **cuts off** after lag $q$ (i.e. $\rho_s = 0$ for $s > q$, since $\gamma_s = 0$ there), while the PACF **decays** (geometrically or in a damped sinusoid) as $k \to \infty$.
- For an [[Autoregressive Process|$\mathrm{AR}(p)$]] process: the ACF **decays** as $s \to \infty$ (geometrically, or as a damped sinusoid, depending on the roots of the characteristic polynomial), while the PACF **cuts off** after lag $p$ (i.e. $\beta_k = 0$ for $k > p$).

This "mirrored cutoff/decay" behaviour is the standard tool for reading off a candidate order $(p, q)$ from sample ACF/PACF plots when fitting an [[ARMA Process|ARMA]] model.

### Worked example (MA(1))
For $y_t = e_t + \theta e_{t-1}$, the ACF is $\rho_1 = \dfrac{\theta}{1+\theta^2}$, $\rho_s = 0$ for $s \geq 2$ — a clean cutoff at lag $1$. The PACF instead decays geometrically:
$$
\beta_k = (-1)^{k+1} \frac{(1-\theta^2)\theta^k}{1 - \theta^{2(k+1)}}, \qquad k \geq 1.
$$

### Sources of autocorrelation in regression residuals (MA2003B)
**Autocorrelation** — correlation of a series with its own past values — arises from cycles/trends not captured by an explanatory model (the cyclical pattern ends up in the residuals), from omitted relevant variables that are themselves correlated, or from an incorrectly specified functional form (which can produce runs of same-signed residuals). The same phenomenon can occur in cross-sectional data measured repeatedly on the same subject, where it is called *spatial* autocorrelation.

### Sample ACF and PACF in practice (MA3001B)
With $n$ observations of a white-noise series, the sample autocorrelations are approximately $N(0,1/n)$, so bars outside $\pm1.96/\sqrt n$ are significant at about 5% ($\pm0.139$ for $n=200$). The sample PACF at lag $k$ is the last coefficient of an AR($k$) fitted by Yule-Walker (`method='ywm'`) or OLS. Joint tests over several lags use the [[Ljung-Box Test]]. Reading guide, extending the AR/MA table above:

| Pattern | ACF | PACF |
|---|---|---|
| AR($p$) | decays | cuts off after lag $p$ |
| MA($q$) | cuts off after lag $q$ | decays |
| ARMA($p,q$) | decays | decays |
| seasonality of period $s$ | spikes at $s,2s,3s$ | spike at $s$ |
| trend not removed | decays very slowly from near 1 | large spike at lag 1 |

So the plots are read on the differenced (stationary) series. On monthly CO2 after a first difference ($n=525$, band $\pm0.086$), the ACF has spikes of $0.92$, $0.90$ and $0.88$ at lags 12, 24 and 36, and the PACF a spike of $0.38$ at lag 12, as the table predicts for seasonality. This is the annual cycle that the [[Periodogram]] also finds. The order read from the plots is a starting point for [[ARIMA Model|ARIMA]] identification; the [[Cross-Correlation Function]] extends the idea to two series.

## See also
- [[Autocovariance function]]
- [[Moving Average Process]]
- [[Autoregressive Process]]
- [[ARMA Process]]
- [[Weak Stationarity]]
- [[White Noise]]
- [[Ljung-Box Test]]
- [[Cross-Correlation Function]]
- [[Periodogram]]
- [[ARIMA Model]]
