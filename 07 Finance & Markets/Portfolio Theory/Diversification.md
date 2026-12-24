---
title: "Diversification"
domain: "Finance & Markets"
course: "Portfolio Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 2 (Mean Variance Analysis)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 2 slides (Mean variance); Elton, Gruber, Brown & Goetzmann, Modern Portfolio Theory and Investment Analysis"
tags: [mathematics-of-portfolios, portfolio-theory]
---
## Definition
**Diversification** is reducing risk by spreading the investment among assets whose returns are not perfectly correlated. It separates risk into two parts:
- **specific** (diversifiable, idiosyncratic) risk, which disappears with many assets;
- **market** (systematic, non-diversifiable) risk, which comes from the covariances and remains.

## Properties
### Equal weights in $N$ assets
With $w_i=\frac1N$, let $\overline{\sigma^2}$ be the average variance and $\overline{c}$ the average covariance between different assets. Then
$$
\sigma_P^2=\frac1N\,\overline{\sigma^2}+\Big(1-\frac1N\Big)\overline c .
$$
*Proof.* $\sigma_P^2=\frac1{N^2}\sum_i\sigma_i^2+\frac1{N^2}\sum_{i\ne j}\sigma_{ij}$. The first sum is $N\overline{\sigma^2}$, and the second has $N(N-1)$ terms, so it is $N(N-1)\overline c$. $\blacksquare$

As $N\to\infty$, $\sigma_P^2\to\overline c$. With independent assets the limit is 0, and with positively correlated ones it is not. Consequently $\overline c$ cannot be negative for arbitrarily many assets.

### A mixture is never riskier than the average of the risks
For $w_i\ge0$ with sum 1, $\sigma_P\le\sum_iw_i\sigma_i$, with equality only if all the assets with positive weight have correlation 1. *Proof*: $\sigma_P^2=\sum_{i,j}w_iw_j\rho_{ij}\sigma_i\sigma_j\le\big(\sum_iw_i\sigma_i\big)^2$. $\blacksquare$ The expected return, on the other hand, is exactly the weighted average ([[Portfolio expected return]]). Risk falls without paying in expected return.

### Two assets
With $\rho_{12}<\min\left(\frac{\sigma_1}{\sigma_2},\frac{\sigma_2}{\sigma_1}\right)$ there is a mixture, without short sales, with less variance than either of the two. With $\rho_{12}=-1$ it reaches zero ([[Minimum variance portfolio]]).

### Only market risk is paid for
In equilibrium, no one pays a premium for a risk that can be eliminated free. It is the central idea of the [[CAPM]] and of [[Arbitrage Pricing Theory]].

### Where it fails
Correlations tend to rise in crises, just when they are needed. And joining assets reduces the risk only if it is measured well: [[Value at Risk]] can increase on diversifying ([[Coherent Risk Measure]]).

## Examples
Shares with deviation 30 % and pairwise correlation 0.3. Then $\overline{\sigma^2}=0.09$ and $\overline c=0.027$.

| $N$ | $\sigma_P$ |
|---|---|
| 1 | 30.0 % |
| 5 | 19.9 % |
| 20 | 17.4 % |
| 100 | 16.6 % |
| $\infty$ | 16.4 % |

Twenty shares eliminate almost everything that can be eliminated.

## See also
[[Portfolio variance]], [[Minimum variance portfolio]], [[Efficient frontier]], [[Single-index model]], [[Beta (CAPM)]], [[Coherent Risk Measure]]
