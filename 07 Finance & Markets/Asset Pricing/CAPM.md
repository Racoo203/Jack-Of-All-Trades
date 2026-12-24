---
title: "CAPM"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 3 (CAPM)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 3 slides (CAPM); problem sheet 4; Elton, Gruber, Brown & Goetzmann, Modern Portfolio Theory and Investment Analysis, ch. 13"
tags: [mathematics-of-portfolios, asset-pricing, capm]
---
## Definition
The **Capital Asset Pricing Model** says that, in equilibrium, the expected return of each asset is
$$
E[R_i]=R_F+\beta_i\,(E[R_M]-R_F),\qquad\beta_i=\frac{\operatorname{Cov}(R_i,R_M)}{\sigma_M^2},
$$
where $M$ is the market portfolio, with all the risky assets in proportion to their value.

**Assumptions.** Investors use mean and variance over the same single period; all have the same expectations; they lend and borrow without limit at $R_F$; there are no taxes, transaction costs or limits on short sales; the assets are divisible and all are traded; nobody influences prices.

## Properties
### Derivation
1. Each investor holds the tangency portfolio ([[Two-fund separation theorem]]).
2. With the same expectations, it is the same for all. As supply equals demand, it is the market $M$.
3. The first-order condition of the [[Optimal risky portfolio]] is $E[R_i]-R_F=k\operatorname{Cov}(R_i,R_M)$ for every $i$, with the same $k$.
4. Applying it to $M$ itself, $k=\frac{E[R_M]-R_F}{\sigma_M^2}$. Substitute. $\blacksquare$

### What it says
- Only market risk is rewarded. A share with a lot of specific risk and beta 0 has expected return $R_F$.
- The relation is linear in beta: the [[Security market line]].
- Efficient portfolios also satisfy the [[Capital market line]].

### As a price
If the asset pays $X$ in one period, $E[R]=\frac{E[X]}{P}-1$ and
$$
P=\frac{E[X]}{1+R_F+\beta(E[R_M]-R_F)}=\frac1{1+R_F}\Big[E[X]-\frac{\operatorname{Cov}(X,R_M)}{\sigma_M^2}(E[R_M]-R_F)\Big].
$$
The second, the certainty-equivalent form, is deduced by substituting $\beta=\frac{\operatorname{Cov}(X,R_M)}{P\sigma_M^2}$, and does not have $P$ on the right.

### Alpha
$\alpha_i=E[R_i]-\big[R_F+\beta_i(E[R_M]-R_F)\big]$ (Jensen). In the model it is 0. If it is positive, the asset is cheap.

### Tests
- The time-series regression $R_{it}-R_{Ft}=\alpha_i+\beta_i(R_{Mt}-R_{Ft})+\varepsilon_{it}$ must give $\alpha_i=0$.
- The empirical line is usually flatter than the theoretical: low betas earn more than predicted, and high ones less.
- Size and book-to-market explain differences that beta does not ([[Fama-French Three-Factor Model]]).
- **Roll's critique**: the true market portfolio is not observable (it includes houses, human capital). With *any* efficient portfolio in the place of $M$ the relation is exact by algebra, so what is really tested is whether the index used is efficient.

### Relaxing the assumptions
Without a risk-free asset, with taxes, or without short sales: [[Zero-Beta CAPM]]. Without mean-variance: [[Arbitrage Pricing Theory]].

### Historical tests
<!-- ADDED: from BE352 Asset Pricing -->
- **Fama and MacBeth (1973)**, NYSE 1926-1968, 20 portfolios by beta: positive premium for beta, and no effect of $\beta^2$ or of the residual risk. In favour ([[Fama-MacBeth Regression]]).
- **Banz (1981)**: with the same beta, small companies earn more.
- **Fama and French (1992)**: after separating size from beta, the relation of beta with returns is flat.

The joint test that all alphas are 0 is the [[GRS Test]], and the patterns that remain are the [[Asset Pricing Anomalies]].

### From the discount factor
<!-- ADDED: from BE352 Asset Pricing -->
The CAPM is the case in which the [[Stochastic Discount Factor]] is linear in the market return, $m=a-bR_M$. The more general version is the [[Consumption CAPM]].

## Examples
**Two assets that form the market** (course). $A$ and $B$ with market weights ⅓ and ⅔, $E[R_M]=13\%$, $\sigma_M=9\%$ and $\beta_A=\frac{35}{27}$. As $\frac13\beta_A+\frac23\beta_B=1$, $\beta_B=\frac{23}{27}$. With $R_F=6.25\%$, $E[R_A]=6.25+\frac{35}{27}(6.75)=15\%$ and $E[R_B]=12\%$, and $\frac{15+24}3=13$.

**Is it well valued?** $R_F=3$, $E[R_M]=11$, $\beta=2$: the CAPM gives 19 %. A share for which 16 % is expected has $\alpha=-3$: it is expensive.

## See also
[[Beta (CAPM)]], [[Security market line]], [[Capital market line]], [[Optimal risky portfolio]], [[Zero-Beta CAPM]], [[Fama-French Three-Factor Model]], [[Arbitrage Pricing Theory]], [[Efficient Market Hypothesis]], [[Consumption CAPM]], [[GRS Test]], [[Fama-MacBeth Regression]]
