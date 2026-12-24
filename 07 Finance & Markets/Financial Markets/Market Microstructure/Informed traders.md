---
title: "Informed traders"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
unit: "Market Microstructure"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Hambly, Xu and Yang (2023), Recent advances in reinforcement learning in finance; Kyle (1985), Continuous auctions and insider trading"
tags: [big-data-in-finance, market-microstructure, information, trading]
---
## Definition
**Informed traders** trade on information that is not yet reflected in the price: they buy when they expect the price to rise and sell when they expect it to fall. The information may be private research, faster processing of public news or, illegally, inside information. Those who trade for other reasons (liquidity needs, rebalancing, hedging) are called uninformed, liquidity or **noise traders**.

## Properties
### Both useful and costly
Their trades push the price toward the true value, which is [[Price Discovery]]. The same trades cause losses to [[Market makers]], who respond with a wider spread ([[Adverse selection]]).

<!-- ADDED: canonical, not in source notes -->
### Kyle's model (one period)
The asset value is $v\sim N(p_0,\Sigma_0)$. The informed trader knows $v$ and submits $x$. Noise traders submit $u\sim N(0,\sigma_u^2)$, independent of $v$. The market maker sees only the total $y=x+u$ and sets $p=E[v\mid y]$.

*Trader.* Conjecture a linear price $p=p_0+\lambda y$. Expected profit is $x(v-p_0-\lambda x)$, which is maximal at
$$x=\beta(v-p_0),\qquad \beta=\frac1{2\lambda}.$$
*Market maker.* Since $(v,y)$ is jointly normal,
$$\lambda=\frac{\operatorname{Cov}(v,y)}{\operatorname{Var}(y)}=\frac{\beta\Sigma_0}{\beta^2\Sigma_0+\sigma_u^2}.$$
Substituting $\beta=1/(2\lambda)$ and solving,
$$\beta=\frac{\sigma_u}{\sqrt{\Sigma_0}},\qquad \lambda=\frac{\sqrt{\Sigma_0}}{2\sigma_u}.$$
- $\lambda$ (**Kyle's lambda**) is the price change per unit of order flow, a measure of [[Market impact]]. $1/\lambda$ measures market depth.
- The trader hides behind the noise: more noise trading ($\sigma_u$) means lower impact and a larger informed order.
- $\operatorname{Var}(v\mid y)=\Sigma_0-\lambda\beta\Sigma_0=\tfrac12\Sigma_0$: half of the private information reaches the price in one round.

## Examples
Let $p_0=50$, $\sqrt{\Sigma_0}=2$ and $\sigma_u=10{,}000$ shares. Then $\lambda=2/20{,}000=10^{-4}$ dollars per share and $\beta=5{,}000$. If $v=53$, the informed trader buys $15{,}000$ shares and the expected price is $50+10^{-4}(15{,}000)=51.50$. The expected profit is $15{,}000\times1.50=\$22{,}500$.

## See also
[[Fundamental traders]], [[Adverse selection]], [[Price Discovery]], [[Market impact]], [[Efficient Market Hypothesis]]
