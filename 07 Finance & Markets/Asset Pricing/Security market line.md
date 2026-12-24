---
title: "Security market line"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 3 (CAPM)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 3 slides (CAPM); problem sheet 4"
tags: [mathematics-of-portfolios, asset-pricing, capm]
---
## Definition
The **security market line** (SML) is the graph of the [[CAPM]] in the plane $(\beta,E[R])$:
$$
E[R_i]=R_F+(E[R_M]-R_F)\,\beta_i .
$$
It passes through $(0,R_F)$ and $(1,E[R_M])$. In equilibrium **every** asset and portfolio is on it, efficient or not.

## Properties
### Argument by arbitrage, and its limit
Suppose two portfolios with the same beta and different expected return. Buying the better one and selling the worse, without own money, the beta is 0 and the expected gain positive. The flow of orders raises the price of the first and lowers that of the second until they are equal.

> [!warning] Course deck
> The slides say that this operation has "zero risk". It has zero **market** risk. The specific risk of both remains, unless the two portfolios are well diversified. The rigorous derivation of the CAPM is the equilibrium one, and the argument without that gap is the one of [[Arbitrage Pricing Theory]].

### Why it is a line
A portfolio with weights $1-\beta$ in the risk-free asset and $\beta$ in the market has beta $\beta$ and return $R_F+\beta(E[R_M]-R_F)$. Any asset with that beta must return the same.

### Reading mispricing
The vertical distance to the line is the alpha.
- **Above**: more return than corresponds, *undervalued*. It is bought, the price rises and the expected return falls.
- **Below**: *overvalued*.

### What moves it
A higher $R_F$ shifts it. Greater risk aversion makes it steeper: the premium $E[R_M]-R_F$ increases.

### Against the CML
The [[Capital market line]] uses $\sigma$ and contains only efficient portfolios.

## Examples
**From two assets** (course). $(\beta,E[R])=(0.8,\,9.4)$ and $(1.3,\,13.4)$ are on the SML. The slope is $\frac{13.4-9.4}{0.5}=8$ and $R_F=9.4-0.8(8)=3$, so $E[R_M]=11$. An asset with $\beta=2$ must return 19 %.

**Mispricing.** With that line, a share with $\beta=1.2$ should return 12.6 %. If 14 % is expected, $\alpha=1.4$: it is undervalued.

## See also
[[CAPM]], [[Beta (CAPM)]], [[Capital market line]], [[Arbitrage portfolio]], [[Zero-Beta CAPM]], [[Asset Pricing Anomalies]]
