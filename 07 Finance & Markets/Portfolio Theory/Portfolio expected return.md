---
title: "Portfolio expected return"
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
A portfolio invests a proportion $w_i$ of the wealth in asset $i$, with $\sum_iw_i=1$. If the return of asset $i$ is $R_i$ with mean $\mu_i$, the return of the portfolio and its expected value are
$$
R_P=\sum_{i=1}^Nw_iR_i=w^TR,\qquad \mu_P=E[R_P]=\sum_{i=1}^Nw_i\mu_i=w^T\mu .
$$
$w_i<0$ is a short sale ([[Long and Short Positions]]).

## Properties
### Why the returns are averaged
*Proof.* With initial wealth $W$, $w_iW$ is in asset $i$ and ends as $w_iW(1+R_i)$. The total is $W\sum_iw_i(1+R_i)=W(1+\sum_iw_iR_i)$. $\blacksquare$

It is exact for **simple** returns, $R=\frac{P_1-P_0}{P_0}$. For logarithmic returns it is only an approximation, since the logarithm of a sum is not the sum of the logarithms. Those add up over time.

### Correlations do not matter
The expectation is linear, so $\mu_P$ does not depend on the dependence between assets. The risk does ([[Portfolio variance]]). That asymmetry is what makes [[Diversification]] work.

### Range
Without short sales, $\min\mu_i\le\mu_P\le\max\mu_i$. With them, $\mu_P$ can be any number, as long as the $\mu_i$ are not all equal.

### Estimation
$\mu_i$ is usually estimated with the average of past returns, $\bar R_i$, whose standard error is $\sigma_i/\sqrt T$. With $\sigma=20\%$ a year and 25 years, it is 4 points: of the size of the mean itself. Expected returns are the worst-estimated input of the [[Markowitz model]].

## Examples
**Two assets** (course). $\mu=(12\%,15\%)$ and $w=(0.25,0.75)$: $\mu_P=0.03+0.1125=14.25\%$.

**With a short sale.** The same assets with $w=(-0.5,1.5)$: $\mu_P=-6+22.5=16.5\%$, more than either.

## See also
[[Portfolio variance]], [[Expected Value]], [[Markowitz model]], [[Efficient frontier]], [[Long and Short Positions]]
