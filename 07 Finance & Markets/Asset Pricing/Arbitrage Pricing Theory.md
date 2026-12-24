---
title: "Arbitrage Pricing Theory"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 5 (Arbitrage Pricing Theory)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 5 slides (APT) and APT exercise; Ross (1976)"
tags: [mathematics-of-portfolios, asset-pricing, factor-models, arbitrage]
---
## Definition
**Arbitrage Pricing Theory** (APT, Ross): if the returns follow a [[Factor model]] with $K$ factors and there is no arbitrage, the expected returns are linear in the sensitivities:
$$
E[R_i]=\lambda_0+\lambda_1b_{i1}+\dots+\lambda_Kb_{iK}.
$$
$\lambda_0=R_F$ if there is a risk-free asset. $\lambda_k$ is the **risk premium** of factor $k$: the excess return of a portfolio with sensitivity 1 to it and 0 to the others, $\lambda_k=E[R_{(k)}]-R_F$.

> [!warning] Course deck
> One slide writes $\lambda_1=E(R_i)-R_F$, with the index of the asset. It is that of the portfolio of factor 1.

## Properties
### Proof (without specific risk)
Take weights $w$ with zero cost and zero sensitivity to every factor:
$$
\sum_iw_i=0,\qquad\sum_iw_ib_{ik}=0\ \ (k=1,\dots,K).
$$
Its return is $\sum w_ia_i+\sum w_ie_i$. If the portfolio is large and spread out, the second sum is approximately 0. Then the return is certain, and as it costs nothing, it must be 0: $\sum_iw_iE[R_i]=0$.

So every $w$ orthogonal to $\mathbf 1,b_1,\dots,b_K$ is orthogonal to the vector of expected returns. By linear algebra, that vector is a linear combination of $\mathbf 1,b_1,\dots,b_K$. The coefficients are $\lambda_0,\dots,\lambda_K$. $\blacksquare$

With specific risk, the statement is approximate: the sum of the squares of the deviations is bounded, so only a few assets can be far from the plane. For an individual share it is not guaranteed.

### Geometry
With one factor it is a line, and with two a plane in $(b_1,b_2,E[R])$. Three assets (not aligned) determine it. A fourth outside allows arbitrage ([[Arbitrage portfolio]]).

### Against the CAPM
| | [[CAPM]] | APT |
|---|---|---|
| Based on | equilibrium, mean-variance | absence of arbitrage |
| Needs | the market portfolio | a factor model and many assets |
| Factors | one, identified | several, without saying which |
| Holds for | every asset | well-diversified portfolios, and almost all assets |

Both are compatible: if the CAPM holds and the returns have $K$ factors, $\lambda_k=\beta_{I_k}(E[R_M]-R_F)$.

### Tests
First regress each asset on the factors over time to estimate $b_{ik}$; afterwards, regress the average returns on the $b_{ik}$ to estimate $\lambda_k$ (Fama and MacBeth do it period by period). As the theory does not name the factors, it is easy to find some that fit by chance.

## Examples
**Plane by three portfolios.** $A$: $E=12$, $b=(1,0.5)$. $B$: $E=13.4$, $b=(3,0.2)$. $C$: $E=12$, $b=(3,-0.5)$. Subtracting $C$ from $B$, $0.7\lambda_2=1.4$, so $\lambda_2=2$. Then $A$ and $C$ give $\lambda_0+\lambda_1=11$ and $\lambda_0+3\lambda_1=13$:
$$
E[R]=10+b_1+2b_2 .
$$
A portfolio with $b=(2,0)$ must return 12.

**Arbitrage with one factor.** $E[R]=0.08+0.05\,b$ is the line of $A$ and $B$; a third portfolio $C$ is above it. See [[Arbitrage portfolio]].

## See also
[[Factor model]], [[Arbitrage portfolio]], [[CAPM]], [[Fama-French Three-Factor Model]], [[No-arbitrage principle]], [[Diversification]], [[Fundamental Theorem of Asset Pricing]], [[Fama-MacBeth Regression]]
