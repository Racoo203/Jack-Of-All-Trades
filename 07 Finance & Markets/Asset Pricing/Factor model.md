---
title: "Factor model"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 5 (Arbitrage Pricing Theory)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 4 and 5 slides (Index model; APT); problem sheet 5"
tags: [mathematics-of-portfolios, asset-pricing, factor-models]
---
## Definition
A **factor model** (multi-index model) explains the returns by $K$ common factors:
$$
R_i=a_i+b_{i1}I_1+\dots+b_{iK}I_K+e_i,
$$
with $E[e_i]=0$, $\operatorname{Cov}(e_i,I_k)=0$ and $\operatorname{Cov}(e_i,e_j)=0$ for $i\ne j$. $b_{ik}$ is the **sensitivity** (loading) of asset $i$ to factor $k$.

The [[Single-index model]] is the case $K=1$.

## Properties
### Covariances
In matrix form, $R=a+BI+e$ with $B$ of size $N\times K$, and
$$
V=B\,\Sigma_I\,B^T+D,\qquad D=\operatorname{diag}(\sigma_{e1}^2,\dots,\sigma_{eN}^2).
$$
If the factors are uncorrelated, $\sigma_{ij}=\sum_kb_{ik}b_{jk}\sigma_{Ik}^2$ for $i\ne j$. *Proof*: expand $\operatorname{Cov}(b_i^TI+e_i,\ b_j^TI+e_j)$, and the terms with $e$ are zero. $\blacksquare$

### Uncorrelated factors can always be obtained
Regress $I_2$ on $I_1$ and use the residual as the second factor, and so on. The model says the same with other $a$ and $b$. The sensitivities to an index change if another is added, except when they are uncorrelated.

### Parameters
With uncorrelated factors, $2N+KN+2K$. Between the $3N+2$ of one index and the $\frac{N(N+3)}2$ of Markowitz.

### Where factors come from
| Type | Example |
|---|---|
| Macroeconomic | inflation, industrial production, credit spread |
| Characteristics | size, value ([[Fama-French Three-Factor Model]]) |
| Sectors | one index per industry |
| Statistical | [[Principal Component Analysis]], [[Factor Analysis - The Orthogonal Factor Model]] |

### Description, not price
It does not say what return corresponds to each sensitivity. That is added by the absence of arbitrage ([[Arbitrage Pricing Theory]]).

### More factors is not always better
They always improve the fit in the past. Out of sample, beyond a few, they usually worsen the forecast of the correlations.

## Examples
**From the course.** Uncorrelated indices with means 8 and 4 and deviations 2 and 2.5. Share $A$: $a=2$, $b=(0.8,0.9)$, $\sigma_e=2$. Share $B$: $a=3$, $b=(1.1,1.3)$, $\sigma_e=1$.
$$
\begin{aligned}
E[R_A]&=2+0.8(8)+0.9(4)=12\\
\sigma_A^2&=0.64(4)+0.81(6.25)+4=11.62\\
\sigma_{AB}&=0.8(1.1)(4)+0.9(1.3)(6.25)=10.83
\end{aligned}
$$

**In matrices.**

```python
import numpy as np
B = np.array([[1., 2], [.5, 1], [1.5, -1]])
V = B @ np.diag([4., 9]) @ B.T + np.diag([1., 2, 3])
print(V)
# [[ 41.  20. -12.]
#  [ 20.  12.  -6.]
#  [-12.  -6.  21.]]
```

## See also
[[Single-index model]], [[Arbitrage Pricing Theory]], [[Fama-French Three-Factor Model]], [[Principal Component Analysis]], [[Factor Analysis - The Orthogonal Factor Model]], [[Multiple Linear Regression]], [[Stochastic Discount Factor]], [[Fama-MacBeth Regression]]
