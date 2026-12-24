---
title: "Consumption CAPM"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Topic 4 - The CAPM"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Topic 4 slides and past tests; Pennacchi, Theory of Asset Pricing, ch. 4; Cochrane, Asset Pricing, ch. 1"
tags: [asset-pricing, consumption, capm]
---
## Definition
The **consumption CAPM** says that the premium of an asset depends on how its return moves with the marginal utility of consumption:
$$
E[R]-R_F=-\frac{\delta R_F}{U'(c_0)}\operatorname{Cov}\big(U'(\tilde c_1),R\big),
$$
with $R$ and $R_F=1+r_F$ gross returns.

## Properties
### Derivation
From $E[mR]=1$ ([[Stochastic Discount Factor]]):
1. $E[m]E[R]+\operatorname{Cov}(m,R)=1$.
2. For the risk-free asset, $E[m]=\frac1{R_F}$.
3. So $E[R]-R_F=-R_F\operatorname{Cov}(m,R)$.
4. Substitute $m=\delta\frac{U'(\tilde c_1)}{U'(c_0)}$. $\blacksquare$

### What it says
$U'$ is decreasing: it is high when consumption is low (bad times).

| Covariance of $R$ with $U'(\tilde c_1)$ | Pays well in | Premium |
|---|---|---|
| zero | independent of consumption | 0, however volatile it is |
| negative | good times | positive: it adds risk |
| positive | bad times | **negative**: it is insurance, like a [[Put option]] |

People accept losing on average with insurance because it pays when a pound is worth more.

### The CAPM as a special case
Suppose there is an asset $M$ with $R_M=-a\,U'(\tilde c_1)+b$, $a>0$. Then $\operatorname{Cov}(U'(\tilde c_1),R_i)=-\frac1a\operatorname{Cov}(R_M,R_i)$. Write the formula for $i$ and for $M$, and divide:
$$
\frac{E[R_i]-R_F}{E[R_M]-R_F}=\frac{\operatorname{Cov}(R_i,R_M)}{\operatorname{Var}(R_M)}=\beta_i .\qquad\blacksquare
$$
It is the [[CAPM]], if $M$ is the market. The condition holds, for example, with quadratic utility and consumption equal to all wealth.

### Consumption betas
<!-- ADDED: canonical, not in source notes -->
With $U'(c)=c^{-\gamma}$ and small consumption growth $g$, $m\approx\delta(1-\gamma g)$ and
$$
E[R]-R_F\approx\gamma\operatorname{Cov}(g,R).
$$

### Equity premium puzzle
<!-- ADDED: canonical (Mehra and Prescott), not in source notes -->
With $E[R]-R_F\approx6\%$, $\sigma_R\approx16\%$, $\sigma_g\approx2\%$ and correlation at most 1, $\gamma\ge\frac{0.06}{0.16\cdot0.02}\approx19$. With a realistic correlation it is much greater. No one behaves with so much aversion, and with it the risk-free rate would also be wrong. It is the main empirical failure of the model.

### Against the CAPM
It is more general, since it does not need to observe all wealth. But consumption is measured badly and late, so in practice factor models are used: their factors are meant to substitute the marginal utility.

## Examples
With the numbers of the [[Stochastic Discount Factor]] ($c_1=1.06$ or $0.96$, $\gamma=2$): the share $(1.2,0.9)$ has a premium of $+1.5\%$ and the insurance $(0,1)$ of $-9.4\%$. The second is more volatile and returns less.

## See also
[[Stochastic Discount Factor]], [[Consumption and Portfolio Choice]], [[CAPM]], [[Relative Risk Aversion]], [[Factor model]], [[Put option]]
