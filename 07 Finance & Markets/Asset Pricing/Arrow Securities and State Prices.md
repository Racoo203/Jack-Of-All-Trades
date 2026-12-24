---
title: "Arrow Securities and State Prices"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Topic 3 - Linear Pricing and Arbitrage"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Topic 3 slides and exercises; Pennacchi, Theory of Asset Pricing, ch. 4.3"
tags: [asset-pricing, state-prices]
---
## Definition
Two dates and $S$ states. The payoffs of $J$ securities form a matrix $x$ of size $S\times J$: rows are states, and columns securities.

The **Arrow security** of state $s$ pays 1 in that state and 0 in the others. Its price $\alpha_s$ is the **state price**.

Any payoff is a portfolio of them, so by the [[Law of One Price]]
$$
p_j=\sum_{s=1}^S\alpha_sx_{sj},\qquad\text{in matrices}\quad p=\alpha\,x .
$$

## Properties
### How to construct them
If $x$ is square and invertible, the columns of $x^{-1}$ are the portfolios that replicate the Arrow securities, because $x\,x^{-1}=I$. Their prices are
$$
\alpha=p\,x^{-1}.
$$
In general all of them can be made if and only if $\operatorname{rank}(x)=S$: the market is complete ([[Complete and Incomplete Financial Markets]]). If not, there are infinitely many $\alpha$ compatible with $p$.

### Three ways of writing the same
| | Definition | From $\alpha$ |
|---|---|---|
| State price | $\alpha_s$ | |
| [[Stochastic Discount Factor]] | $m_s$ | $\alpha_s/\pi_s$ |
| Risk-neutral probability | $\hat\pi_s$ | $(1+r_F)\,\alpha_s$ |

*Proof.* The price of the Arrow security is $E[m\,\mathbf 1_s]=\pi_sm_s$, and discounted at $r_F$ under $\hat\pi$ it is $\frac{\hat\pi_s}{1+r_F}$. $\blacksquare$

### The risk-free rate
Buying one of each pays 1 for certain: $\sum_s\alpha_s=\frac1{1+r_F}$.

### Sign and arbitrage
If there is no arbitrage, $\alpha$ can be chosen with every $\alpha_s>0$ ([[Fundamental Theorem of Asset Pricing]]). $\alpha_s\le0$ means that a prize in state $s$ is given away.

### With returns
If one is given gross returns $g=x/p$ instead of payoffs, the equations are $1=\sum_s\alpha_sg_{sj}$.

## Examples
**Synthesising** (course). Three states with probabilities $0.4,0.4,0.2$, and three assets with prices $0.74$, $0.75$, $0.89$:
$$
x=\begin{pmatrix}1&1&0\\1&0&1\\0&1&3\end{pmatrix},\qquad x^{-1}=\frac14\begin{pmatrix}1&3&-1\\3&-3&1\\-1&1&1\end{pmatrix}.
$$
The first Arrow security is ¼ of asset 1, ¾ of asset 2 and −¼ of asset 3. Then:

| State | $\alpha_s$ | $m_s=\alpha_s/\pi_s$ | $\hat\pi_s$ |
|---|---|---|---|
| 1 | 0.525 | 1.3125 | 0.544 |
| 2 | 0.215 | 0.5375 | 0.223 |
| 3 | 0.225 | 1.125 | 0.233 |

$\sum\alpha_s=0.965$, so $r_F=3.63\%$. An asset that pays $(1,3,0)$ is worth $0.525+3(0.215)=1.17$.

**From two shares and a bond** (course). $r_F=10\%$, $A$ is worth 11 and pays $(15,12,9)$, $B$ is worth 9 and pays $(12,10,7.5)$, equally likely states. $\hat\pi=(0.367,0.3,0.333)$, $\alpha=(0.333,0.273,0.303)$ and $m=(1,0.818,0.909)$. All positive: no arbitrage.

```python
import numpy as np
x = np.array([[1, 1, 0], [1, 0, 1], [0, 1, 3.]])
a = np.linalg.solve(x.T, [.74, .75, .89])          # p = a x
print(a.round(3), round(1/a.sum() - 1, 4))         # [0.525 0.215 0.225] 0.0363
```

## See also
[[Law of One Price]], [[Fundamental Theorem of Asset Pricing]], [[Stochastic Discount Factor]], [[Risk-neutral pricing]], [[Complete and Incomplete Financial Markets]], [[Replicating Portfolio]]
