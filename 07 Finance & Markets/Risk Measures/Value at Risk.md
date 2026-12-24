---
title: "Value at Risk"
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
The **Value at Risk** at confidence $1-q$ (for example 95 %, $q=0.05$) over a given horizon is the loss that is exceeded only with probability $q$. If $X$ is the return:
$$
\operatorname{VaR}(X)=-t,\qquad\begin{cases}P(X<t)=q&\text{continuous}\\ t=\max\{x:P(X<x)\le q\}&\text{discrete}\end{cases}
$$
$t$ is the $q$-quantile. The minus sign turns a loss into a positive number, and a **negative** VaR means that even that quantile is a gain.

It is given in money: multiply by the value of the portfolio. Without horizon and confidence level the number has no meaning.

## Properties
### Normal case
If $X\sim N(\mu,\sigma^2)$, with $z_{q}=\Phi^{-1}(q)$,
$$
\operatorname{VaR}=-(\mu+z_q\sigma),\qquad z_{0.05}=-1.645,\ z_{0.025}=-1.960,\ z_{0.01}=-2.326 .
$$
If the mean is about 0 and the returns are independent, the VaR of $h$ days is $\sqrt h$ times that of one. With mean different from 0, dependence or heavy tails, that rule fails.

### Three ways to calculate it
1. **Parametric**: assume a distribution, as above.
2. **Historical**: the quantile of the past returns.
3. **Monte Carlo**: simulate the model and take the quantile ([[Monte Carlo Method]]).

They are checked afterwards by counting: with 95 % confidence, the loss should exceed the VaR about 1 day in 20.

### It says nothing of what lies beyond
Two portfolios with the same 95 % VaR can lose, in the worst 5 %, a little more or everything. The [[Tail Value at Risk]] averages that part.

### It can penalise diversification
VaR is not subadditive, so it is not a [[Coherent Risk Measure]]. *Example*: two independent loans, each loses 100 with probability 0.04 and 0 otherwise. The 95 % VaR of each is 0. Together, the probability of losing at least 100 is $1-0.96^2=0.0784>0.05$, so the VaR is 100. For jointly normal returns this does not happen.

> [!warning] Course deck
> A caption reads a VaR of \$657,942 as a 5 % probability that the value of the portfolio *falls to* that figure. VaR is the size of the **loss**, and not the final value.

## Examples
**Discrete** (course). $-7$ % with probability 0.04 and $5.5$ % with 0.96; £100 million. $P(X<-7)=0$ and $P(X<5.5)=0.04\le0.05$, so $t=5.5$ and the 95 % VaR is $-$£5.5 million, a gain. With 97 % confidence, $0.04>0.03$, so $t=-7$ and the VaR is £7 million. A jump from $-5.5$ to 7 by changing the level: the VaR ignored a loss of probability 4 %.

**Continuous** (course). $f(x)=0.00075\,(100-(x-5)^2)$ on $[-5,15]$. $F(-3)=0.028$ and $F(-2)=0.0608$. Interpolating, $t\approx-2.3$ (exact, $-2.293$): the VaR of £100 million is £2.3 million.

**Normal** (course). $N(8,8^2)$ %, 97.5 %, £200 million: $t=8-1.96(8)=-7.68$ and the VaR is £15.36 million.

## See also
[[Tail Value at Risk]], [[Expected shortfall]], [[Shortfall probability]], [[Coherent Risk Measure]], [[Risk-Averse Stochastic Programming]], [[Normal distribution]]
