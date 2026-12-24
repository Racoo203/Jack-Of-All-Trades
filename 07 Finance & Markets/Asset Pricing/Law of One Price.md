---
title: "Law of One Price"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Topic 3 - Linear Pricing and Arbitrage"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Topic 3 slides; Cochrane, Asset Pricing, ch. 4"
tags: [asset-pricing, arbitrage]
---
## Definition
In a market without frictions, two portfolios with the same payoff in every state have the same price. Equivalently, the price is **linear** on the payoffs that can be traded:
$$
P(\beta_1X_1+\beta_2X_2)=\beta_1P(X_1)+\beta_2P(X_2).
$$

## Properties
### The two statements are equivalent
*Proof.* A portfolio $z$ pays $xz$ and costs $p\cdot z$. If equal payoffs have equal prices, $P(X)=p\cdot z$ is well defined whatever $z$ with $xz=X$ is used, and it is linear because $p\cdot z$ is. Conversely, if $P$ is a function of the payoff, two portfolios with the same payoff cost the same. $\blacksquare$

### Equivalent to the existence of state prices
The law holds if and only if there is an $\alpha$ (of any sign) with $p=\alpha x$. *Proof.* The law says that $xz=0$ implies $p\cdot z=0$, that is, $p$ is orthogonal to the null space of $x$. That is the row space of $x$, so $p$ is a combination of its rows. $\blacksquare$

### It is weaker than the absence of arbitrage
No arbitrage implies the law: if two equal payoffs had different prices, one would sell the dear one and buy the cheap one. The converse is false (see the example), because the law does not require $\alpha>0$ ([[Fundamental Theorem of Asset Pricing]]).

### It prices redundant securities
If a payoff can be replicated, its price is that of the replica. It is what is used with options ([[Replicating Portfolio]]).

### In practice it fails sometimes
It needs short sales, the same buying and selling price and no costs. When the parent company was worth less than its stake in a listed subsidiary, short selling the subsidiary was difficult or very expensive ([[Limits of Arbitrage]]).

## Examples
**It holds and there is arbitrage** (course). Two states, assets with payoffs $(1,5)$ and $(0,5)$, both with price 3. $\alpha=(0,0.6)$ prices both, so the law holds. But buying the first and selling the second costs 0 and pays $(1,0)$.

**It fails.** Assets $(1,1)$ at 1, $(1,0)$ at 0.6 and $(0,1)$ at 0.5. The last two together pay the same as the first and cost 1.1. No $\alpha$ exists.

## See also
[[Fundamental Theorem of Asset Pricing]], [[Arrow Securities and State Prices]], [[No-arbitrage principle]], [[Limits of Arbitrage]], [[Replicating Portfolio]], [[Put-call parity]]
