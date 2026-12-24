---
title: "Arbitrage portfolio"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 5 (Arbitrage Pricing Theory)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 5 slides (APT) and APT exercise"
tags: [mathematics-of-portfolios, asset-pricing, arbitrage]
---
## Definition
In a [[Factor model]], an **arbitrage portfolio** is a set of positions $w$ that satisfies:
1. it needs no money: $\sum_iw_i=0$;
2. it has no factor risk: $\sum_iw_ib_{ik}=0$ for each factor $k$;
3. it has no specific risk (well-diversified assets): $\sum_iw_ie_i\approx0$;
4. it has positive return: $\sum_iw_iE[R_i]>0$.

[[Arbitrage Pricing Theory]] says that (1) to (3) imply that the return is 0. If one that satisfies all four exists, the prices are wrong.

## Properties
### How to construct it
Suppose that $C$ is above the plane of the others.
1. With the *correctly priced* portfolios, find $D$ with the same sensitivities as $C$: $\sum x_i=1$, $\sum x_ib_{ik}=b_{Ck}$.
2. Buy $C$ and sell $D$ for the same amount. If $C$ is below, the opposite.

With $K$ factors, $K+1$ portfolios in general position are needed for $D$. The gain per pound is the vertical distance from $C$ to the plane.

### It disappears by being used
Buying $C$ raises its price and lowers its expected return until it is on the plane. That is why prices are assumed to be without arbitrage ([[No-arbitrage principle]]).

### It is weaker than a pure arbitrage
A pure arbitrage never loses. This one depends on the factor model being right, on the sensitivities being well estimated and on the diversification eliminating the specific risk. In reality there are also costs, limits on short sales, and the risk that the difference grows before it closes.

## Examples
**One factor.** $A$: $E=10\%$, $b=0.4$. $B$: $E=14\%$, $b=1.2$. The line is $E=0.08+0.05b$. $C$: $E=13\%$, $b=0.8$, and the line gives 12 %.

$D=\frac12A+\frac12B$ has $b=0.8$ and $E=12\%$. Sell £100 of $D$ (£50 of $A$, £50 of $B$) and buy £100 of $C$:

| | Money | Sensitivity | Expected |
|---|---|---|---|
| $A$ | −50 | −20 | −5 |
| $B$ | −50 | −60 | −7 |
| $C$ | +100 | +80 | +13 |
| Total | 0 | 0 | **+1** |

The gain is certain, whatever the factor does.

> [!warning] Course deck
> In the exercise with the plane $10+b_1+2b_2$ and a portfolio $D$ with $b=(2,0)$ that returns 10 % instead of 12 %, one buys £100 of $A$ and £100 of $C$ and sells £200 of $D$. The solution gives a gain of £400. The returns are in percent, so it is £4.

## See also
[[Arbitrage Pricing Theory]], [[Factor model]], [[No-arbitrage principle]], [[Long and Short Positions]], [[Security market line]], [[Limits of Arbitrage]]
