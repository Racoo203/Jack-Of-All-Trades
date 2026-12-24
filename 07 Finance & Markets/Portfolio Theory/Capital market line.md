---
title: "Capital market line"
domain: "Finance & Markets"
course: "Portfolio Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 3 (CAPM)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 3 slides (CAPM); problem sheet 4"
tags: [mathematics-of-portfolios, portfolio-theory, capm]
---
## Definition
The **capital market line** (CML) is the efficient frontier of the [[CAPM]], the line from the risk-free asset through the market portfolio $M$:
$$
E[R_P]=R_F+\frac{E[R_M]-R_F}{\sigma_M}\,\sigma_P .
$$

## Properties
### Derivation
With a [[Risk-free asset]], the efficient portfolios are on the tangent line ([[Two-fund separation theorem]]). If all investors agree on $\mu$, $V$ and $R_F$, all hold the same risky portfolio. As every asset has an owner, that portfolio contains each asset in proportion to its market value: it is $M$. The line joining $(0,R_F)$ and $(\sigma_M,E[R_M])$ is the one given. $\blacksquare$

### Reading
Expected return = price of time + price of risk × amount of risk. The slope is the [[Sharpe ratio]] of the market, the **market price of risk**.

### Only efficient portfolios are on it
Individual shares and undiversified portfolios are **below**. $P$ is on the CML if and only if $\rho_{PM}=1$: from the security market line, $E[R_P]-R_F=\rho_{PM}\,\sigma_P\,\frac{E[R_M]-R_F}{\sigma_M}$.

### CML against SML
| | CML | [[Security market line]] |
|---|---|---|
| Horizontal axis | $\sigma_P$, total risk | $\beta_i$, market risk |
| Valid for | efficient portfolios | every asset and portfolio |
| Slope | $\frac{E[R_M]-R_F}{\sigma_M}$ | $E[R_M]-R_F$ |

## Examples
**From the course.** $R_F=10$, $E[R_M]=15$, $\sigma_M=15$. A portfolio with $\beta=1.5$ and expected return 17.5 is on the SML. Is it efficient? On the CML, a return of 17.5 corresponds to $\sigma=\frac{17.5-10}{1/3}=22.5$. It is efficient only if its deviation is 22.5; if it is greater, it has risk without reward.

**Building a point.** To obtain that 22.5 of risk, $\alpha=\frac{22.5}{15}=1.5$: invest 150 % in the market, borrowing 50 %.

## See also
[[Security market line]], [[CAPM]], [[Optimal risky portfolio]], [[Sharpe ratio]], [[Two-fund separation theorem]], [[Efficient frontier]]
