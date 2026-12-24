---
title: "Fama-MacBeth Regression"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Lectures 6-7 - Empirical Methods in Asset Pricing"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Topic 4 slides and Lectures 6-7; Cochrane, Asset Pricing, ch. 12; Fama & MacBeth (1973), Journal of Political Economy 81"
tags: [asset-pricing, empirical-methods, regression]
---
## Definition
Estimates the premium of each risk factor or characteristic in a panel of $N$ assets and $T$ periods:
1. **Time series**, one regression per asset: $R_{it}^e=a_i+\beta_i^\top f_t+\varepsilon_{it}$, which gives $\hat\beta_i$. A window of 60 months is common. If $X$ is a characteristic such as size, this step is not needed.
2. **Cross-section**, one regression per period: $R_{it}^e=\delta_{0t}+\delta_{1t}^\top\hat\beta_i+e_{it}$.
3. **Average** over time:
$$
\hat\delta=\frac1T\sum_{t=1}^T\hat\delta_t,\qquad\widehat{\operatorname{Var}}(\hat\delta)=\frac1{T(T-1)}\sum_{t=1}^T(\hat\delta_t-\hat\delta)^2 .
$$

> [!warning] Course deck
> The slides divide the sum by $T$ only. That is the variance of one $\hat\delta_t$. That of their mean needs another $\frac1T$. Without it, all the $t$ statistics come out $\sqrt T$ times too small.

## Properties
### What it tests
With the CAPM: $\delta_0=0$ (excess returns), $\delta_1=E[R_M^e]>0$, and any other variable that is added must have coefficient 0.

### Why the errors are like this
In a given month the returns of the shares are correlated, so the errors of an ordinary regression with all the data would be too small. Here each month gives **one** estimate, and only its variation over time is used. It is valid if the $\hat\delta_t$ are not autocorrelated. If they are, use Newey-West.

### Each $\hat\delta_{1t}$ is a portfolio return
$\hat\delta_t=(X^\top X)^{-1}X^\top R_t$ is a combination of returns with fixed weights. For the slope, the weights add up to 0 and give a beta of 1: it is the return of a zero-cost portfolio with unit exposure.

### Errors in variables
$\hat\beta_i$ has error, which biases $\hat\delta_1$ towards 0 (and $\hat\delta_0$ upwards). Two remedies:
- use portfolios instead of shares, whose betas are estimated better;
- **Shanken's correction** of the errors.

For a single cross-section with average returns,
$$
\operatorname{Var}(\hat\lambda)=\frac1T\Big[(\beta^\top\beta)^{-1}\beta^\top\Sigma\beta(\beta^\top\beta)^{-1}\big(1+\lambda^\top\Sigma_f^{-1}\lambda\big)+\Sigma_f\Big].
$$
The factor $1+\lambda^\top\Sigma_f^{-1}\lambda$ multiplies the first term and not $\Sigma_f$. The slides multiply everything. To test that all the pricing errors are zero, the statistic is $\hat u^\top\operatorname{Cov}(\hat u)^{+}\hat u$, with the (generalised) *inverse*, which the slides omit.

### How large is the effect
A coefficient is multiplied by a typical difference of $X$. In the example of the course, the coefficient of size is $-2.49$ and its cross-sectional deviation 2.07: one deviation more of size, 5.15 % less return a year.

### Historical result
Fama and MacBeth (1973), with shares of the NYSE from 1926 to 1968 in 20 portfolios by beta: a positive premium for beta, and no effect of $\beta^2$ or of residual risk. It favours the CAPM. Fama and French (1992), with later data, find a flat relation with beta, and significant size and book-to-market.

### Against portfolio sorting
It allows many controls at once, and in exchange assumes linearity ([[Portfolio Sorting]]).

## Examples
Simulated data in which the CAPM holds:

```python
import numpy as np
rng = np.random.default_rng(3)
N, T = 25, 600
beta = np.linspace(.5, 1.5, N)
f = rng.normal(.6, 4.5, T)                        # market excess return, % per month
R = np.outer(f, beta) + rng.normal(0, 2, (T, N))  # the CAPM holds: no alphas

X = np.column_stack([np.ones(T), f])
b = np.linalg.lstsq(X, R, rcond=None)[0][1]       # stage 1: N time series
Z = np.column_stack([np.ones(N), b])
d = np.linalg.lstsq(Z, R.T, rcond=None)[0].T      # stage 2: T cross sections
est, se = d.mean(0), d.std(0, ddof=1) / np.sqrt(T)
print(est.round(2), se.round(2), (est / se).round(1), f.mean().round(2))
# [-0.08  0.99] [0.06 0.19] [-1.5  5.2] 0.9
```

The slope is close to the average market premium in the sample, 0.90, and the intercept is not significant.

## See also
[[Portfolio Sorting]], [[GRS Test]], [[Beta Estimation]], [[CAPM]], [[Arbitrage Pricing Theory]], [[Multiple Linear Regression]]
