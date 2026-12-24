---
title: "Fundamental Theorem of Asset Pricing"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Topic 3 - Linear Pricing and Arbitrage"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Topic 3 slides and exercises; Pennacchi, Theory of Asset Pricing, ch. 4.3; Cochrane, Asset Pricing, ch. 4"
tags: [asset-pricing, arbitrage, state-prices]
---
## Definition
There are $S$ states and $J$ securities, with payoff matrix $x$ ($S\times J$) and prices $p$. A portfolio $z$ is an **arbitrage** if
$$
\begin{pmatrix}-p\\x\end{pmatrix}z\ge0\quad\text{and is not zero}:
$$
it takes nothing from us today or in any state, and gives something in at least one.

**Theorem.**
1. There is no arbitrage if and only if there are strictly positive state prices, $\alpha\gg0$ with $p=\alpha x$.
2. If there is no arbitrage, $\alpha$ is unique if and only if the market is complete, $\operatorname{rank}(x)=S$.

## Properties
### Proof of 1
*Positive state prices exclude arbitrage.* If $p=\alpha x$, $p\cdot z=\sum_s\alpha_s(xz)_s$. If $xz\ge0$ and is not zero, the cost is positive. If $xz=0$, the cost is 0. No $z$ satisfies the definition.

*No arbitrage gives positive state prices.* The set of attainable cash flows
$$
M=\Big\{\begin{pmatrix}-p\\x\end{pmatrix}z:\ z\in\mathbb R^J\Big\}\subseteq\mathbb R^{S+1}
$$
(the **market span**) is a subspace. No arbitrage means that it touches the positive orthant only at 0. So it does not intersect the simplex $\Delta=\{y\ge0,\sum y_i=1\}$, which is compact and convex. By the separating hyperplane theorem there is $\phi$ with $\phi\cdot y>\sup_{v\in M}\phi\cdot v$ for all $y\in\Delta$. As $M$ is a subspace, the supremum is finite only if $\phi\cdot v=0$ on $M$. So $\phi\cdot y>0$ on $\Delta$, and with $y=e_i$, every $\phi_i>0$. Now $\phi\cdot(-p,x)z=0$ for every $z$ gives $\phi_0p=(\phi_1,\dots,\phi_S)x$. Take $\alpha_s=\phi_s/\phi_0$. $\blacksquare$

### Proof of 2
If $\operatorname{rank}(x)=S$, the rows of $x$ are independent and $p=\alpha x$ has at most one solution. If not, there is $h\ne0$ with $hx=0$, and $\alpha+\epsilon h$ is another positive solution for small $\epsilon$. $\blacksquare$

> [!warning] Course deck
> The slides say that a market is complete if and only if $x$ is *invertible*. That holds only if there are as many securities as states. In general the condition is rank $S$, and it allows redundant securities.

### Equivalent forms
Positive state prices, a positive [[Stochastic Discount Factor]] and an equivalent risk-neutral measure ([[Risk-neutral pricing]]) are the same statement: $\alpha_s=\pi_sm_s=\frac{\hat\pi_s}{1+r_F}$. In continuous time, the theorem is formulated with an equivalent martingale measure ([[Equivalent Probability Measures]]).

### Neither preferences nor probabilities appear
Only which states are possible. That is why it is stronger than an equilibrium model, and also says less: it does not say *what* the state prices are.

### How to find the arbitrage
Calculate $\alpha$. If some $\alpha_s\le0$, make the portfolio that replicates the Arrow security of $s$: it costs $\alpha_s\le0$ and pays 1 in $s$ ([[Arrow Securities and State Prices]]).

## Examples
**Negative state price** (course). Assets $(1,1)$ at 1 and $(1.5,0.5)$ at 2. $\alpha_1+\alpha_2=1$ and $1.5\alpha_1+0.5\alpha_2=2$ give $\alpha=(1.5,-0.5)$. Buying 1.5 of the first and selling 1 of the second pays $(0,1)$ and *gives* 0.5 today.

**Zero state price** (course). Four assets by gross returns, in rows by state:
$$
g=\begin{pmatrix}0&1&0&1\\2&1&2&2\\0&1&1&1\\2&1.5&2&0\end{pmatrix}.
$$
Asset 3 pays the same as asset 1 and moreover 1 in state 3: $\alpha=(0.4,0.3,0,0.2)$. Buying £1 of asset 3 and selling £1 of asset 1 is an arbitrage. If the 2 of asset 3 in state 2 is changed to 1, $\alpha=(0.1,0.3,0.3,0.2)$. There is no arbitrage, and $r_F=\frac1{0.9}-1=\frac19$.

## See also
[[No-arbitrage principle]], [[Arrow Securities and State Prices]], [[Law of One Price]], [[Stochastic Discount Factor]], [[Complete and Incomplete Financial Markets]], [[Risk-neutral pricing]], [[Farkas' Lemma]]
