---
title: "GARCH Model"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 4 - Risk and Uncertainty"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 4 R script and FTSE 100 data (2000-2021); Engle (1982); Bollerslev (1986)"
tags: [big-data-in-finance, time-series-analysis, time-series, volatility]
---
## Definition
A **generalised autoregressive conditional heteroskedasticity (GARCH)** model lets the variance of a return depend on past returns. The **GARCH(1,1)** model is
$$r_t=\mu+\varepsilon_t,\qquad \varepsilon_t=\sigma_tz_t,\qquad \sigma_t^2=\omega+\alpha\varepsilon_{t-1}^2+\beta\sigma_{t-1}^2,$$
with $z_t$ independent, mean 0, variance 1, and $\omega>0$, $\alpha,\beta\ge0$. With $\beta=0$ it is the **ARCH(1)** model. Here $\sigma_t^2=\operatorname{Var}(r_t\mid\mathcal F_{t-1})$ is known at time $t-1$.

## Properties
### What it explains
Daily returns are almost uncorrelated, but their squares are not: large moves follow large moves (**volatility clustering**). Returns also have fat tails. GARCH produces both, even when $z_t$ is normal.

### Unconditional variance
If $\alpha+\beta<1$, taking expectations with $E[\varepsilon_{t-1}^2]=E[\sigma_{t-1}^2]=\bar\sigma^2$ gives
$$\bar\sigma^2=\omega+(\alpha+\beta)\bar\sigma^2\quad\Longrightarrow\quad\bar\sigma^2=\frac{\omega}{1-\alpha-\beta}.$$
So $\varepsilon_t$ is [[White Noise|white noise]] with constant unconditional variance, although its conditional variance changes.

### ARMA form and persistence
Let $\nu_t=\varepsilon_t^2-\sigma_t^2$, which has conditional mean zero. Substituting $\sigma_t^2=\varepsilon_t^2-\nu_t$,
$$\varepsilon_t^2=\omega+(\alpha+\beta)\varepsilon_{t-1}^2+\nu_t-\beta\nu_{t-1},$$
an [[ARMA Process|ARMA(1,1)]] for the squared shocks. The sum $\alpha+\beta$ is the **persistence**.

### Forecasts
For $h\ge1$,
$$E_t[\sigma_{t+h}^2]=\bar\sigma^2+(\alpha+\beta)^{h-1}(\sigma_{t+1}^2-\bar\sigma^2).$$
The forecast returns to $\bar\sigma^2$ with half-life $\ln(0.5)/\ln(\alpha+\beta)$ periods.

### Fat tails
With normal $z_t$, $E[\varepsilon_t^4]=3E[\sigma_t^4]\ge3(E[\sigma_t^2])^2$, so the kurtosis exceeds 3 whenever $\sigma_t^2$ varies.

### Estimation
By [[Maximum Likelihood Estimate|maximum likelihood]]: compute $\sigma_t^2$ recursively from a starting value and maximise
$$\ell(\theta)=-\frac12\sum_{t=1}^n\left[\ln(2\pi)+\ln\sigma_t^2+\frac{\varepsilon_t^2}{\sigma_t^2}\right].$$
There is no closed form. With non-normal $z_t$ the same estimator remains consistent under general conditions if the mean and variance are correctly specified (*quasi*-maximum likelihood), but the standard errors must be adjusted. Nested models are compared with a [[Likelihood Ratio Test]].

> [!warning] Testing a parameter on its boundary
> Under $H_0:\alpha=0$ the parameter lies on the edge of the allowed region, and $\beta$ is not identified. The usual $\chi^2$ reference is then not exact. With statistics as large as those below the conclusion does not change.

### Adding realized variance (GARCH-X)
The lecture script also estimates $\sigma_t^2=\omega+\alpha\varepsilon_{t-1}^2+\beta\sigma_{t-1}^2+c\,RV_{t-1}$, with [[Realized Volatility|realized variance]] as an extra regressor. It measures yesterday's variance much more precisely than the single squared return.

## Examples
Class data, FTSE 100 daily returns in percent, 4 January 2000 to 31 December 2021 (5,547 days). The sample kurtosis is 10.3. The autocorrelation at lag 1 is $-0.04$ for returns and $0.20$ for squared returns. Estimates re-computed in Python with a normal likelihood:

| Model | $\omega$ | $\alpha$ | $\beta$ | Other | Log-likelihood |
|---|---|---|---|---|---|
| Constant variance | 1.324 | | | | $-8653.7$ |
| ARCH(1) | 0.820 | 0.447 | | | $-8292.7$ |
| GARCH(1,1) | 0.021 | 0.110 | 0.873 | | $-7519.3$ |
| GARCH-X | 0.024 | 0.012 | 0.669 | $c=0.333$ | $-7414.4$ |

- GARCH against ARCH: $LR=2(8292.7-7519.3)=1546.8$, against a 5% critical value of 3.84.
- Persistence $0.983$, half-life about 40 days, unconditional variance $1.21$.
- With $RV$ included, $\alpha$ falls to almost zero: the squared return adds little.
- After GARCH(1,1), the Ljung-Box statistic with 10 lags on squared standardised residuals is $7.5$ (p-value $0.68$), against $3439.5$ for squared returns. The kurtosis of the residuals is $4.2$, so a [[Student's t distribution]] for $z_t$ would fit better.

## See also
[[GJR-GARCH Model]], [[Realized Volatility]], [[HAR Model]], [[ARMA Process]], [[Volatility (Financial)]], [[Stochastic volatility]], [[Likelihood Ratio Test]]
