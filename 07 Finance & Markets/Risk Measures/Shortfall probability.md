---
title: "Shortfall probability"
domain: "Finance & Markets"
course: "Risk Measures"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 1 (Utility Theory and Investment Risk)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 1 slides (Risk Measures)"
tags: [mathematics-of-portfolios, risk-measures]
---
## Definition
The **shortfall probability** is the probability that the return ends below a benchmark level $L$:
$$
P(X<L)=\sum_{x<L}P(X=x)\quad\text{or}\quad\int_{-\infty}^Lf(x)\,dx .
$$
$L$ may be 0, an inflation rate, the return of an index, or the level at which a fund cannot pay.

If the distribution has mass exactly at $L$, it must be agreed whether it counts. The formula of the course includes it ($x\le L$).

## Properties
### It does not say how bad it is
Losing 1 and losing 100 count the same. That is why it is accompanied by the [[Expected shortfall]], $E[\max(L-X,0)]$, which weighs by the amount.

It can even reward risk: a gamble with a little probability of an enormous loss has a small shortfall probability.

### It is the inverse question of VaR
Here the level is fixed and the probability is calculated. In the [[Value at Risk]] the probability is fixed and the level is found.

### Normal case, and Roy's rule
If $X\sim N(\mu,\sigma^2)$, $P(X<L)=\Phi\!\left(\frac{L-\mu}\sigma\right)$. <!-- ADDED: canonical (Roy), not in source notes --> Minimising it is maximising $\frac{\mu-L}\sigma$ (**safety first**, Roy). With $L=R_F$ that is the [[Sharpe ratio]], so the portfolio is the tangent one ([[Optimal risky portfolio]]).

Without normality there is still a bound for $\mu>L$, by Chebyshev's inequality: $P(X\le L)\le\frac{\sigma^2}{(\mu-L)^2}$.

### With time
For independent normal annual returns that are added, the probability after $n$ years is $\Phi\!\left(\frac{(L-\mu)\sqrt n}{\sigma}\right)$ for an average level $L<\mu$, and it goes to 0. This does **not** mean that the risk disappears: the possible loss in money grows with $n$.

## Examples
**Discrete** (course). $-7$ with probability 0.04 and $5.5$ with 0.96. With $L=0$: $0.04$.

**Continuous** (course). $f(x)=0.00075\,(100-(x-5)^2)$ on $[-5,15]$, $L=0$:
$$
\int_{-5}^0f(x)\,dx=0.15625 .
$$

**Normal.** $\mu=8$, $\sigma=8$, $L=0$: $\Phi(-1)=0.159$.

## See also
[[Value at Risk]], [[Expected shortfall]], [[Variance and semi-variance]], [[Sharpe ratio]], [[Normal distribution]]
