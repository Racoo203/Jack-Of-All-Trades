---
title: "GRS Test"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Lectures 6-7 - Empirical Methods in Asset Pricing"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Lectures 6-7 slides; Gibbons, Ross & Shanken (1989), Econometrica 57; Cochrane, Asset Pricing, ch. 12"
tags: [asset-pricing, empirical-methods, hypothesis-testing]
---
## Definition
The **Gibbons-Ross-Shanken test** asks whether a factor model prices $N$ assets *jointly*. In
$$
R_t^e=\alpha+Bf_t+\varepsilon_t,\qquad\varepsilon_t\sim N(0,\Sigma)\text{ i.i.d.},
$$
with $K$ factors that are excess returns, $H_0:\alpha_1=\dots=\alpha_N=0$. The statistic is
$$
J=\frac{T-N-K}N\cdot\frac{\hat\alpha^\top\hat\Sigma^{-1}\hat\alpha}{1+\hat\mu_f^\top\hat\Sigma_f^{-1}\hat\mu_f}\ \sim\ F_{N,\,T-N-K}\quad\text{under }H_0,
$$
where $\hat\Sigma$ and $\hat\Sigma_f$ divide by $T$. With one factor the denominator is $1+\widehat{SR}_f^2$.

## Properties
### Why $\alpha=0$
If the factors are excess returns, their premium is their own mean, $\lambda=E[f]$. The model $E[R^e]=B\lambda$ then says that the regression has no intercept. If the factor is not traded (consumption growth), this test does not serve, and cross-sectional regressions are used ([[Fama-MacBeth Regression]]).

### Where it comes from
Given the factors, $\hat\alpha\sim N\Big(\alpha,\ \frac1T\big(1+\hat\mu_f^\top\hat\Sigma_f^{-1}\hat\mu_f\big)\Sigma\Big)$: it is the usual variance of an intercept, which increases with the mean of the regressor. If $\Sigma$ were known, $\hat\alpha^\top\operatorname{Var}(\hat\alpha)^{-1}\hat\alpha\sim\chi^2_N$. Estimating it with an independent Wishart matrix turns the $\chi^2$ into an $F$ (Hotelling's $T^2$). For large $T$, $NJ$ is approximately $\chi^2_N$.

### Economic meaning
$$
\hat\alpha^\top\hat\Sigma^{-1}\hat\alpha=\widehat{SR}{}^2_{N+K}-\widehat{SR}{}^2_K .
$$
It is the increase of the maximum squared [[Sharpe ratio]] on adding the $N$ assets to the factors. If the model is right, the factors already contain the tangency portfolio, and the assets add nothing ([[Optimal risky portfolio]]). In the CAPM it tests whether the index used is mean-variance efficient, which is the point of Roll's critique.

### Why not $N$ separate tests
With 25 assets, at 5 % one expects some significant alpha by chance. Besides, the alphas are correlated.

### Cautions
- It needs $T>N+K$, and loses power if $N$ is close to $T$.
- It assumes normality and constant variance.
- A rejection can come from tiny alphas estimated with much precision, so their size is also reported (average $\lvert\alpha\rvert$).

## Examples
```python
import numpy as np
from scipy import stats

def grs(R, F):                                    # excess returns: T x N assets, T x K factors
    T, N = R.shape; K = F.shape[1]
    X = np.column_stack([np.ones(T), F])
    B = np.linalg.lstsq(X, R, rcond=None)[0]; E = R - X @ B; a = B[0]
    S = E.T @ E / T; mu = F.mean(0); Sf = np.atleast_2d(np.cov(F.T, bias=True))
    J = (T-N-K)/N * (a @ np.linalg.solve(S, a)) / (1 + mu @ np.linalg.solve(Sf, mu))
    return J, stats.f.sf(J, N, T-N-K)

rng = np.random.default_rng(0); T, N = 600, 10
F = rng.normal(.6, 4.5, (T, 1)); e = rng.normal(0, 2, (T, N))
R = F @ np.linspace(.5, 1.5, N)[None] + e
print(np.round(grs(R, F), 3))                     # true alphas = 0
print(np.round(grs(R + .25*(np.arange(N) < 3), F), 5))   # three alphas of 0.25 % a month
# [0.79  0.639]
# [4.46695 0.     ]
```

In the first case $J=0.79$ and it is not rejected. In the second, with three alphas of 0.25 % a month, $p<0.0001$.

## See also
[[CAPM]], [[Fama-MacBeth Regression]], [[Fama-French Three-Factor Model]], [[Sharpe ratio]], [[Optimal risky portfolio]]
