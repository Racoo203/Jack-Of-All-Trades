---
title: "Beta Estimation"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Lectures 6-7 - Empirical Methods in Asset Pricing"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Lectures 6-7 slides; Scholes & Williams (1977); Dimson (1979); Hollstein & Prokopczuk (2016), Estimating Beta, JFQA 51"
tags: [asset-pricing, capm, empirical-methods]
---
## Definition
[[Beta (CAPM)|Beta]] is not observed. The usual estimate is the slope of
$$
R_{it}^e=\alpha_i+\beta_iR_{Mt}^e+\varepsilon_{it}
$$
over a past window: 60 monthly returns, or a year of daily ones (with a minimum of about 200).

## Properties
### Precision
$\operatorname{se}(\hat\beta)=\frac{\sigma_\varepsilon}{\sigma_M\sqrt T}$. With monthly data, $\sigma_\varepsilon=8\%$, $\sigma_M=4.5\%$ and $T=60$, it is 0.23: a beta of 1 has an interval of about 0.5 to 1.5.

### Which window
- **Longer**: less error, but beta may have changed.
- **More frequent data**: the precision improves with the number of data in the same period of time, but the error of non-synchronous trading appears.

### Shares that trade little
If the last price of a share is from hours before, its return reflects part of the market of the next day, and the beta comes out **too low**. For companies that trade much, too high. Two corrections:

**Scholes-Williams**: three simple regressions, on the market of the day before, the same day and the next:
$$
\hat\beta^{SW}=\frac{\hat\beta^-+\hat\beta+\hat\beta^+}{1+2\hat\rho},
$$
with $\hat\rho$ the first autocorrelation of the market.

**Dimson**: a single regression with leads and lags, and add up:
$$
R_{it}=\alpha_i+\sum_{k=-5}^{5}\beta_{ik}R_{M,t+k}+\varepsilon_{it},\qquad\hat\beta^D=\sum_{k=-5}^{5}\hat\beta_{ik}.
$$

### Shrinking
As the most extreme estimates are the ones with most error, they are moved towards 1 or towards the group mean (Blume, Vasicek, in [[Beta (CAPM)]]).

### Other estimators
| Estimator | Idea |
|---|---|
| Realised | covariance over variance with intraday data |
| Dynamic conditional | variances and correlations that change over time (GARCH-DCC) |
| Option-implied | uses expected and not past volatilities |

Hollstein and Prokopczuk compare them: a hybrid method that combines options with past returns (Buss and Vilkov) predicts the realised beta best, and among the others the simple historical one beats the GARCH models.

### Portfolios
Grouping shares averages the errors: this is why tests of the CAPM use portfolios ([[Fama-MacBeth Regression]]).

## Examples
A share with true beta 1.2 whose price incorporates 60 % of the market movement on the day and 40 % on the next:

```python
import numpy as np
rng = np.random.default_rng(0); T = 50_000
m = rng.normal(0, 1, T + 12)
r = 1.2*(.6*m[1:] + .4*m[:-1]) + rng.normal(0, 1.5, T + 11)
m = m[1:]; t = np.arange(5, T + 5)
ols = np.polyfit(m[t], r[t], 1)[0]
X = np.column_stack([np.ones(T)] + [m[t + k] for k in range(-5, 6)])
print(round(ols, 2), round(np.linalg.lstsq(X, r[t], rcond=None)[0][1:].sum(), 2))
# 0.72 1.23
```

The simple regression gives a little more than half, and Dimson recovers 1.2.

## See also
[[Beta (CAPM)]], [[Single-index model]], [[Fama-MacBeth Regression]], [[Simple Linear Regression and Least Squares]], [[Tick Data]]
