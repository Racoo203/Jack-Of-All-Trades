---
title: "Relative Risk Aversion"
domain: "Finance & Markets"
course: "Utility Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 1 (Utility Theory and Investment Risk)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 1 slides (Risk); problem sheet for topic 2"
tags: [mathematics-of-portfolios, utility-theory]
---
## Definition
The **relative risk aversion** is the absolute one multiplied by wealth:
$$
R(W)=-\frac{W\,U''(W)}{U'(W)}=W\,A(W).
$$

| $R'(W)$ | Name | When wealth grows, the proportion in risky assets |
|---|---|---|
| $>0$ | increasing (IRRA) | falls |
| $=0$ | constant (CRRA) | stays the same |
| $<0$ | decreasing (DRRA) | rises |

[[Absolute Risk Aversion]] speaks of the *amount* in pounds, and the relative one of the *percentage*.

## Properties
### It is an elasticity
$R(W)=-\frac{d\ln U'}{d\ln W}$: the percentage by which marginal utility falls when wealth rises 1 %. It has no units, so it can be compared between currencies.

### Premium for a proportional risk
If wealth is $W(1+\varepsilon)$ with $E[\varepsilon]=0$ and small variance $\sigma^2$, the variance of the amount is $W^2\sigma^2$, and by the formula of the absolute premium
$$
\frac\pi W\approx\tfrac12\sigma^2R(W).
$$

### Constant relative aversion is the power or logarithmic utility
*Proof.* $-W U''/U'=k$ means $(\ln U')'=-k/W$, so $U'=cW^{-k}$ with $c>0$. Integrating, $U=c\frac{W^{1-k}}{1-k}+d$ if $k\ne1$, and $U=c\ln W+d$ if $k=1$. $\blacksquare$

In the notation of the course, $U=\frac{W^\gamma-1}\gamma$ has $R=1-\gamma$. The smaller $\gamma$, the greater the aversion: $\gamma=1$ is risk neutral, and $\gamma\to0$ is the logarithm.

### Why CRRA is so common
<!-- ADDED: canonical, not in source notes -->
With $U$ of this type, multiplying initial wealth by a constant multiplies expected utility by another (or adds one, for the logarithm), so the best proportions do not depend on wealth. If moreover the returns are i.i.d., they do not depend on the horizon either. For one risky asset with drift $\mu$ and volatility $\sigma$ in continuous time, the proportion is (Merton)
$$
w^*=\frac{\mu-r}{R\,\sigma^2}.
$$
With $R=1$ it is the Kelly fraction ([[Kelly Criterion & Risk Parity]]).

### Common utilities
| $U(W)$ | $R(W)$ | Type |
|---|---|---|
| $\ln W$ | $1$ | CRRA |
| $\frac{W^\gamma-1}\gamma$ | $1-\gamma$ | CRRA |
| $1-e^{-aW}$ | $aW$ | IRRA |
| $aW-bW^2$ | $\frac{2bW}{a-2bW}$ | IRRA |

### In consumption models
<!-- ADDED: canonical, not in source notes -->
With $U'(c)=c^{-\gamma}$ (here $\gamma$ is the aversion itself), the premium of an asset is approximately $\gamma\operatorname{Cov}(g,R)$, with $g$ the growth of consumption ([[Consumption CAPM]]). $1/\gamma$ is also the elasticity of intertemporal substitution: the same number measures the aversion to risk and to changes over time.

## Examples
**Who is more averse?** (course). Investor A has $\gamma=1$ and B $\gamma=0.5$. $R_A=0$, risk neutral, and $R_B=0.5$. B is more averse.

**How big is a coefficient.** A gamble of $\pm50\%$ of wealth 100. With $R=1$, $CE=\sqrt{50\cdot150}=86.6$: B would pay 13.4 % of wealth to avoid it. With $R=5$, $CE=\left(\frac{50^{-4}+150^{-4}}2\right)^{-1/4}=59.3$, so 40.7 %.

## See also
[[Absolute Risk Aversion]], [[Risk Aversion]], [[Utility function]], [[Kelly Criterion & Risk Parity]], [[Expected utility]], [[Optimal Portfolio Choice under Expected Utility]], [[Consumption CAPM]]
