---
title: "Sharpe ratio"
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
tags: [mathematics-of-portfolios, portfolio-theory, performance]
---
## Definition
The **Sharpe ratio** of a portfolio is its expected excess return per unit of total risk:
$$
S_P=\frac{E[R_P]-R_F}{\sigma_P}.
$$

## Properties
### It is the slope of a line
In the plane $(\sigma,\mu)$, it is the slope from $(0,R_F)$ to $P$. Mixing $P$ with the [[Risk-free asset]] moves along that line, so leverage does not change it: for $\alpha>0$, $\frac{\alpha(\mu_P-R_F)}{\alpha\sigma_P}=S_P$. That is why it serves to compare funds of different risk.

### The greatest is the tangency portfolio
See [[Optimal risky portfolio]]: $S_{\max}^2=(\mu-R_F\mathbf 1)^TV^{-1}(\mu-R_F\mathbf 1)$. If the assets are uncorrelated, $S_{\max}^2=\sum_iS_i^2$: small independent sources of return add up.

### It depends on the period
For i.i.d. returns that are added, the mean grows with $n$ and the deviation with $\sqrt n$, so $S_n=\sqrt n\,S_1$. The monthly one is annualised by $\sqrt{12}$, and always the period must be stated. With autocorrelated returns the factor is another.

### It is an estimate
<!-- ADDED: canonical (Lo), not in source notes -->
With $T$ i.i.d. normal observations, the standard error of $\hat S$ is approximately $\sqrt{\frac{1+\hat S^2/2}T}$. With an annual ratio of 0.5 and 10 years, about 0.33: hardly distinguishable from 0. Choosing the best of many strategies inflates it further.

### When it misleads
- **Undiversified part of a larger portfolio**: what matters is the [[Beta (CAPM)]], and the Treynor ratio $\frac{E[R_P]-R_F}{\beta_P}$ is used.
- **Asymmetric returns**: selling options gives a high ratio until the great loss arrives. It treats gains and losses equally; the [[Sortino ratio]] does not.
- **Negative excess**: with $\mu_P<R_F$, more risk *improves* the ratio.

## Examples
**From the course.** The tangency portfolio with $\mu=14.67$, $\sigma=5.82$ and $R_F=5$: $S=1.66$. Separately, the three shares have $\frac{9}{6}=1.5$, $\frac33=1$ and $\frac{15}{15}=1$.

**Comparison.** Fund $A$: 12 % with deviation 20 %. Fund $B$: 9 % with 10 %. $R_F=3\%$. $S_A=0.45$ and $S_B=0.6$. Borrowing to double $B$ gives $2(9)-3=15\%$ with the same 20 % of $A$.

## See also
[[Sortino ratio]], [[Optimal risky portfolio]], [[Capital market line]], [[Risk-free asset]], [[Differential Sharpe ratio]], [[Kelly Criterion & Risk Parity]], [[GRS Test]], [[Stochastic Discount Factor]]
