---
title: "Variance and semi-variance"
domain: "Finance & Markets"
course: "Risk Measures"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 1 (Utility Theory and Investment Risk)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 1 slides (Risk Measures)"
tags: [mathematics-of-portfolios, risk-measures]
---
## Definition
For a return $R$ with mean $\mu$:
$$
\sigma^2=E[(R-\mu)^2],\qquad \sigma^2_-=E\big[(R-\mu)^2\,\mathbf 1\{R<\mu\}\big].
$$
The first is the **variance**, and the second the (downside) **semi-variance**. Their square roots are the standard deviation and the **semi-deviation**. The semi-variance counts only the results below the mean.

With a sample $r_1,\dots,r_N$ they are averages over $N$, also for the semi-variance: one divides by *all* the observations and not only by those below the mean. For an unbiased variance, multiply by $\frac N{N-1}$.

## Properties
### Variance = lower part + upper part
$\sigma^2=\sigma_-^2+\sigma_+^2$. If the distribution is symmetric about the mean, both are equal and $\sigma^2_-=\frac12\sigma^2$. In that case (for example, normal returns) both rank portfolios with the same mean equally, and the semi-variance adds nothing.

### Why semi-variance
Variance also penalises gains. An asset that returns 10 % or 12 % has more variance than a certain 10 %, and everyone prefers it. With skewed returns (options, credit) the difference matters.

### Why variance is used even so
- It has a simple formula for portfolios, $w^TVw$ ([[Portfolio variance]]). The semi-variance of a portfolio cannot be calculated from those of its assets, because which scenarios are below the mean depends on $w$.
- Expected utility depends only on mean and variance if $U$ is quadratic, or if the returns are jointly normal (more generally, elliptical).

### Properties of the variance
$\operatorname{Var}(R)=E[R^2]-\mu^2$ and $\operatorname{Var}(aR+b)=a^2\operatorname{Var}(R)$. It is measured in squared units, so to compare with the mean one uses $\sigma$.

### With another reference
Replacing $\mu$ by a target $T$ gives the second **lower partial moment**, $E[\max(T-R,0)^2]$, which is used by the [[Sortino ratio]]. With exponent 1 it is the [[Expected shortfall]] below $T$, and with exponent 0 the [[Shortfall probability]].

## Examples
**Three assets with the same mean** (course), 7 equally likely results:

| | A | B | C |
|---|---|---|---|
| Returns | 10, 9, 5, 3, 2, −2, −9 | 13, 11, 2, 0, −1, −2, −5 | 12, 10, 6, 0, −1, −3, −6 |
| Mean | 2.57 | 2.57 | 2.57 |
| Standard deviation | 6.07 | 6.30 | 6.32 |
| Semi-deviation | 4.71 | 3.74 | 4.21 |

A has the smallest deviation and the **largest** semi-deviation: its variability is in the losses. By semi-deviation, B is chosen.

**Discrete** (course). $-7$ with probability 0.04 and $5.5$ with 0.96: $\mu=5$, $\sigma^2=144(0.04)+0.25(0.96)=6$, $\sigma_-^2=5.76$. Almost all the variance is in the loss.

**Continuous** (course). $f(x)=0.00075\,(100-(x-5)^2)$ on $[-5,15]$: $\mu=5$, $\sigma^2=20$ and, by symmetry, $\sigma^2_-=10$.

## See also
[[Portfolio variance]], [[Sortino ratio]], [[Shortfall probability]], [[Expected shortfall]], [[Value at Risk]], [[Markowitz model]]
