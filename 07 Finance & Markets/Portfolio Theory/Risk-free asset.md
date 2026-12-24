---
title: "Risk-free asset"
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
A **risk-free asset** has a return $R_F$ known in advance: $\sigma_F=0$. Buying it is lending at rate $R_F$, and selling it short is borrowing.

In practice, a government bill in the currency of the investor with maturity equal to the horizon is used. It is an approximation: there is still inflation risk, and reinvestment risk if the maturities do not match.

## Properties
### Covariance zero with everything
$R_F$ is constant, so $\operatorname{Cov}(R_F,R_i)=0$. Its [[Beta (CAPM)]] is 0.

### Mixing it with a risky portfolio gives a line
A proportion $\alpha$ in a portfolio $A$ and $1-\alpha$ in the risk-free asset:
$$
\mu_P=(1-\alpha)R_F+\alpha\mu_A,\qquad\sigma_P=\lvert\alpha\rvert\,\sigma_A .
$$
For $\alpha\ge0$, eliminating $\alpha=\sigma_P/\sigma_A$,
$$
\mu_P=R_F+\frac{\mu_A-R_F}{\sigma_A}\,\sigma_P,
$$
a straight line from $(0,R_F)$ through $A$, with slope the [[Sharpe ratio]] of $A$. With $0\le\alpha\le1$ one lends, and with $\alpha>1$ one borrows to invest more in $A$.

### It simplifies the efficient frontier
All investors want the steepest line, which is tangent to the frontier of the risky assets. So all hold the same risky portfolio ([[Optimal risky portfolio]], [[Two-fund separation theorem]]).

### If borrowing costs more than lending
With $R_B>R_L$ there are two tangents. The frontier is a segment from $R_L$ to its tangent portfolio, a piece of the curve, and the ray of $R_B$ from its tangent portfolio.

## Examples
$R_F=5\%$, $\mu_A=14.67\%$, $\sigma_A=5.82\%$.

| $\alpha$ | $\mu_P$ | $\sigma_P$ | |
|---|---|---|---|
| 0.5 | 9.83 % | 2.91 % | lends half |
| 1 | 14.67 % | 5.82 % | all in $A$ |
| 1.5 | 19.50 % | 8.72 % | borrows half of its wealth |

## See also
[[Optimal risky portfolio]], [[Two-fund separation theorem]], [[Capital market line]], [[Sharpe ratio]], [[Interest rate models]]
