---
title: "Expected shortfall"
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
**In this course** (and in the actuarial syllabus), the expected shortfall below a benchmark $L$ is
$$
\operatorname{ES}_L=E[\max(L-X,0)]=\int_{-\infty}^L(L-x)f(x)\,dx,\qquad\text{or}\quad\sum_{x<L}(L-x)P(X=x).
$$
It is an average over **all** the results, where those above $L$ count as 0.

> [!warning] Two meanings of the same name
> In banking and in most books on risk, "expected shortfall at 97.5 %" is the mean loss **within** the worst 2.5 % of cases. That one is conditional, and here is called [[Tail Value at Risk]]. The slides use the first formula and explain it in words with the second. They are different numbers (0.046 and 3.22 in the example below).

## Properties
### Relation between the two
For continuous $X$ and $L=t$ the $q$-quantile, with $\operatorname{VaR}=-t$,
$$
\underbrace{E[-X\mid X<t]}_{\text{mean tail loss}}=\operatorname{VaR}+\frac{\operatorname{ES}_t}{q}.
$$
*Proof.* $\operatorname{ES}_t=E[(t-X)\mathbf 1\{X<t\}]=q\,\big(t+E[-X\mid X<t]\big)$. Solve. $\blacksquare$

### It is an integral of the distribution function
$$
\operatorname{ES}_L=\int_{-\infty}^LF(x)\,dx .
$$
*Proof.* $\max(L-X,0)=\int_{-\infty}^L\mathbf 1\{X\le x\}\,dx$. Take expectations. $\blacksquare$

Therefore $A$ dominates $B$ in the second order if and only if $\operatorname{ES}_L(A)\le\operatorname{ES}_L(B)$ for every $L$ ([[Second-order stochastic dominance]]). And $\operatorname{ES}_L$ increases with $L$ and is convex, with slope $F(L)$.

### It is the price of insurance
$\max(L-X,0)$ is the payoff of a put with strike $L$ ([[Put option]]). $\operatorname{ES}_L$ is the expected cost of guaranteeing the level $L$, without discounting and with real probabilities.

### It combines frequency and severity
$\operatorname{ES}_L=P(X<L)\cdot E[L-X\mid X<L]$: the [[Shortfall probability]] times the average amount that is missing.

## Examples
**Discrete.** $-7$ with probability 0.04 and $5.5$ with 0.96; $L=0$: $7(0.04)=0.28$ %.

**Continuous** (course). $f(x)=0.00075\,(100-(x-5)^2)$ on $[-5,15]$, with $L=-2.293$, the 5 % quantile:
$$
\operatorname{ES}_L=\int_{-5}^{-2.293}(-2.293-x)f(x)\,dx=0.0462 .
$$
On £100 million it is £46,200. The mean loss in the worst 5 % is $2.293+\frac{0.0462}{0.05}=3.218$ %, that is, £3.22 million.

## See also
[[Tail Value at Risk]], [[Value at Risk]], [[Shortfall probability]], [[Second-order stochastic dominance]], [[Put option]], [[Risk-Averse Stochastic Programming]]
