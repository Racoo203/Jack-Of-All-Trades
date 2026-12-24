---
title: "Two-fund separation theorem"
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
**With only risky assets.** Every portfolio of the minimum variance frontier is a combination of any two different portfolios of it.

**With a risk-free asset** (Tobin). Every efficient portfolio is a combination of two funds: the [[Risk-free asset]] and the [[Optimal risky portfolio]].

The decision is separated in two: *which* risky portfolio, the same for all, and *how much* of it, which depends on each one's risk aversion.

## Properties
### Proof with risky assets
The solution of the [[Markowitz model]] is linear in the required return: $w(\mu_P)=g+h\mu_P$, with
$$
g=\frac{V^{-1}(\gamma\mathbf 1-\beta\mu)}\delta,\qquad h=\frac{V^{-1}(\alpha\mu-\beta\mathbf 1)}\delta .
$$
Given two with returns $\mu_1\ne\mu_2$ and another $\mu_P$, choose $x$ with $\mu_P=x\mu_1+(1-x)\mu_2$. Then $w(\mu_P)=x\,w(\mu_1)+(1-x)\,w(\mu_2)$. $\blacksquare$

If both funds are efficient and $0\le x\le1$, the combination is efficient too. With short sales of a fund it may fall on the lower branch.

### Proof with a risk-free asset
Let $\alpha$ be the proportion in a risky portfolio $A$. The attainable points form the line of slope $\theta_A$, the Sharpe ratio of $A$. For any $\sigma_P$, the return $R_F+\theta_A\sigma_P$ is greatest with the greatest $\theta_A$. That is the tangency portfolio, regardless of $\sigma_P$. $\blacksquare$

### What each investor does
| Investor | $\alpha$ | |
|---|---|---|
| very risk averse | near 0 | lends almost everything |
| intermediate | between 0 and 1 | lends a part |
| little risk averse | greater than 1 | borrows and invests more than its wealth |

> [!warning] Course deck
> The slide says that the one who borrows is a "risk-seeking" investor. It is a risk-**averse** investor with low aversion. A true risk seeker has no optimum on the line: it would borrow without limit. And the restriction $\alpha\le1$ that appears in the statement excludes borrowing.

### Hypotheses
Same $\mu$ and $V$ for everyone, one period, short sales allowed, and lending and borrowing at the same rate. If the rates differ, the risky portfolio no longer is the same for all.

### Consequence
If all hold the same risky portfolio, in equilibrium that portfolio is the market ([[Capital market line]], [[CAPM]]). It is also the argument for index funds: a cash account and a broad fund.

## Examples
**Only risky.** From the table of the Markowitz model, the portfolios with $\mu_P=10$ and $14$ are $(0.2745,0.6961,0.0294)$ and $(0.7059,0.1471,0.1471)$. Half of each gives $(0.4902,0.4216,0.0882)$, which is exactly the one with $\mu_P=12$.

**With $R_F=5$.** To obtain 12 with the tangency portfolio (14.67, 5.82): $\alpha=\frac{12-5}{9.67}=0.724$ and $\sigma_P=4.21$, against 4.31 without a risk-free asset.

## See also
[[Optimal risky portfolio]], [[Risk-free asset]], [[Efficient frontier]], [[Capital market line]], [[Markowitz model]], [[Zero-Beta CAPM]]
