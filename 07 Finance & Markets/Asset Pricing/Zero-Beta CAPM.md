---
title: "Zero-Beta CAPM"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Postgraduate lecture, week 7 (Non-standard CAPM)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 week 7 PG slides (Non-standard CAPM); Black (1972); Elton, Gruber, Brown & Goetzmann, Modern Portfolio Theory and Investment Analysis, ch. 14"
tags: [mathematics-of-portfolios, asset-pricing, capm]
---
## Definition
Without a risk-free asset, but with unlimited short sales, the equilibrium is (Black)
$$
E[R_i]=E[R_Z]+\beta_i\,(E[R_M]-E[R_Z]),
$$
where $Z$ is a portfolio uncorrelated with the market, $\beta_Z=0$. Of all of these, the one with least variance is used, and it is the **zero-beta portfolio**.

## Properties
### Derivation
Each investor holds a portfolio of the frontier of risky assets. The market is a combination, with positive weights, of those of all of them, so it too is on the frontier ([[Two-fund separation theorem]]) and is efficient. By the first-order condition of the [[Markowitz model]], $Vw_M=\lambda\mu+\eta\mathbf 1$, that is,
$$
\operatorname{Cov}(R_i,R_M)=\lambda E[R_i]+\eta\quad\text{for every }i .
$$
So $E[R_i]$ is linear in the covariance, and therefore in $\beta_i$: $E[R_i]=c_0+c_1\beta_i$. For $Z$, $\beta=0$ gives $c_0=E[R_Z]$. For $M$, $\beta=1$ gives $c_1=E[R_M]-E[R_Z]$. $\blacksquare$

### Where $Z$ is
Geometrically, the tangent to the frontier at $M$ in the plane $(\sigma,\mu)$ cuts the vertical axis at $E[R_Z]$. With the constants of the Markowitz model,
$$
E[R_Z]=\frac{\beta\mu_M-\gamma}{\alpha\mu_M-\beta}.
$$
$Z$ is always below the [[Minimum variance portfolio]], so it is inefficient, and $E[R_Z]<E[R_M]$.

### It explains the flat line
If in the regressions the intercept is greater than $R_F$, the standard model fails and this one does not.

### Other relaxations of the CAPM
| Change | Result |
|---|---|
| No short sales, with a risk-free asset | the same CAPM: in equilibrium all hold $M$, and nobody sold short |
| Only lending at $R_F$ | the zero-beta equation, with $E[R_Z]\geq R_F$. The efficient frontier is a segment and a curve |
| Lending at $R_L$ and borrowing at $R_B>R_L$ | the zero-beta equation, with $R_L\le E[R_Z]\le R_B$ |
| Taxes on dividends higher than on gains | $E[R_i]=R_F+\beta_i\big[(E[R_M]-R_F)-\tau(\delta_M-R_F)\big]+\tau(\delta_i-R_F)$, with $\delta$ the dividend yield |
| Assets that are not traded (own salary, house) | beta includes the covariance with those assets: one wants shares that do not fall when one's income does |

> [!warning] Course deck
> The slide calls $\tau$ the "capital gains tax rate". It is a combined factor, which depends on the rates on dividends **and** on gains of all investors, and is zero if both are taxed equally.

## Examples
With the three shares of the [[Markowitz model]] and $M=(14,1,3)/18$, whose tangent corresponds to 5 %:
$$
E[R_Z]=\frac{0.86773(14.667)-8.5291}{0.11640(14.667)-0.86773}=5.00 .
$$
The first share has covariance 31.5 with $M$, $\beta=\frac{31.5}{33.83}=0.931$, and $5+0.931(9.667)=14$. It is its expected return.

## See also
[[CAPM]], [[Beta (CAPM)]], [[Security market line]], [[Two-fund separation theorem]], [[Minimum variance portfolio]], [[Markowitz model]]
