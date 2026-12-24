---
title: "Portfolio variance"
domain: "Finance & Markets"
course: "Portfolio Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 2 (Mean Variance Analysis)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 2 slides (Mean variance)"
tags: [mathematics-of-portfolios, portfolio-theory]
---
## Definition
For weights $w$ and covariance matrix $V=(\sigma_{ij})$, with $\sigma_{ij}=\rho_{ij}\sigma_i\sigma_j$,
$$
\sigma_P^2=w^TVw=\sum_iw_i^2\sigma_i^2+\sum_i\sum_{j\ne i}w_iw_j\sigma_{ij}.
$$

## Properties
### Derivation
$\sigma_P^2=E\big[(w^T(R-\mu))^2\big]=w^TE[(R-\mu)(R-\mu)^T]w=w^TVw$. $\blacksquare$ ([[Data Matrix, Mean Vector, and Covariance Matrix]])

As it is a variance, $w^TVw\ge0$: $V$ is always positive semidefinite. It is positive definite if no portfolio other than $w=0$ has a certain return.

### Two assets
$$
\sigma_P^2=w_1^2\sigma_1^2+(1-w_1)^2\sigma_2^2+2w_1(1-w_1)\rho_{12}\sigma_1\sigma_2 .
$$
- $\rho_{12}=1$: $\sigma_P=\lvert w_1\sigma_1+(1-w_1)\sigma_2\rvert$. Without short sales it is the average, with nothing gained.
- $\rho_{12}=-1$: $\sigma_P=\lvert w_1\sigma_1-(1-w_1)\sigma_2\rvert$, which is zero at $w_1=\frac{\sigma_2}{\sigma_1+\sigma_2}$.
- In between, the curve in the plane $(\sigma,\mu)$ is a hyperbola ([[Efficient frontier]]).

### Covariance with a portfolio
$\operatorname{Cov}(R_i,R_P)=(Vw)_i$, so
$$
\sigma_P^2=\sum_iw_i\operatorname{Cov}(R_i,R_P),\qquad\frac{\partial\sigma_P}{\partial w_i}=\frac{(Vw)_i}{\sigma_P}.
$$
The contribution of an asset to the risk depends on its covariance with the portfolio and not on its own variance. From here come the [[Beta (CAPM)]] and risk parity ([[Kelly Criterion & Risk Parity]]).

### Convexity
$w^TVw$ is convex in $w$, so minimising it with linear constraints has no local minima that are not global ([[Convex Function]]).

### Number of parameters
$N$ variances and $\frac{N(N-1)}2$ covariances. With the 350 shares of an index, plus the 350 means, $350+350+61{,}075=61{,}775$ numbers. The [[Single-index model]] reduces them to $3N+2$.

If the sample covariance matrix is estimated with $T\le N$ observations, it is singular.

## Examples
**Two assets** (course). $\sigma=(0.20,0.18)$, covariance $0.01$, $w=(0.25,0.75)$:
$$
\sigma_P^2=0.0625(0.04)+0.5625(0.0324)+2(0.1875)(0.01)=0.024475,\quad\sigma_P=15.6\%,
$$
less than either of the two.

```python
import numpy as np
s = np.array([6, 3, 15]); rho = np.array([[1,.5,.2],[.5,1,.4],[.2,.4,1]])
V = rho * np.outer(s, s)
w = np.array([14, 1, 3]) / 18
print(round(w @ V @ w, 3), (w * (V @ w) / (w @ V @ w)).round(3))
# 33.833 [0.724 0.017 0.259]: variance, and share of it due to each asset
```

## See also
[[Portfolio expected return]], [[Diversification]], [[Minimum variance portfolio]], [[Variance and semi-variance]], [[Single-index model]], [[Markowitz model]], [[Data Matrix, Mean Vector, and Covariance Matrix]]
