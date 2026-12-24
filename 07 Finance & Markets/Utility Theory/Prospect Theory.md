---
title: "Prospect Theory"
domain: "Finance & Markets"
course: "Utility Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Postgraduate lecture, week 8 (Behavioural Finance)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 week 8 PG slides (Behavioural Finance); Kahneman & Tversky (1979), Econometrica 47; Tversky & Kahneman (1992)"
tags: [mathematics-of-portfolios, utility-theory, behavioural-finance]
---
## Definition
**Prospect theory** (Kahneman and Tversky) describes how people actually choose under risk. It changes [[Expected utility]] in three points:
1. what is valued are **gains and losses** with respect to a **reference point**, and not final wealth;
2. the **value function** is concave for gains, convex for losses, and steeper for losses (**loss aversion**):
$$
v(x)=\begin{cases}x^\alpha&x\ge0\\-\lambda(-x)^\beta&x<0\end{cases},\qquad0<\alpha,\beta<1,\ \lambda>1;
$$
3. probabilities are **distorted** by a weighting function, which overweights the small and underweights the large:
$$
w(p)=\frac{p^\gamma}{(p^\gamma+(1-p)^\gamma)^{1/\gamma}} .
$$

It is a *descriptive* theory. Expected utility remains the normative one.

## Properties
### Value of a prospect (cumulative version)
Order the outcomes $x_{-m}<\dots<x_0=0<\dots<x_n$. Then
$$
V=\sum_{i=0}^nv(x_i)\Big[w^+\Big(\sum_{j\ge i}p_j\Big)-w^+\Big(\sum_{j>i}p_j\Big)\Big]+\sum_{i=-m}^{0}v(x_i)\Big[w^-\Big(\sum_{j\le i}p_j\Big)-w^-\Big(\sum_{j<i}p_j\Big)\Big].
$$
The weights are applied to the *cumulative* probabilities, starting from the extremes. The 1979 version weighted each probability separately, and could prefer a dominated option ([[First-order stochastic dominance]]).

Tversky and Kahneman (1992) estimated $\alpha=\beta=0.88$, $\lambda=2.25$, $\gamma=0.61$ for gains and $0.69$ for losses.

### The fourfold pattern
| | Gains | Losses |
|---|---|---|
| **Medium or large probability** | risk averse | risk seeking |
| **Small probability** | risk seeking (lotteries) | risk averse (insurance) |

### What really contradicts expected utility
Preferring 3000 for certain to 4000 with probability 0.8 does **not** contradict it: a concave $U$ explains it. The contradiction appears on joining two choices (**common ratio effect**). Most people also prefer 4000 with probability 0.20 to 3000 with probability 0.25. With $U(0)=0$:
- the first says $U(3000)>0.8\,U(4000)$;
- the second says $0.2\,U(4000)>0.25\,U(3000)$, that is, $0.8\,U(4000)>U(3000)$.

No $U$ satisfies both. It breaks the independence axiom, because the second pair is the first with everything multiplied by ¼.

> [!warning] Course deck
> The slides say several times that expected utility theory recommends the option with the greater *expected value*. That is true only for a risk-neutral investor. The same deck then says that the choice of 3000 is consistent with risk aversion.

### Framing
The same choice described as a gain or as a loss changes the answer. In the "Asian disease" problem, with 600 people at risk, "200 will be saved" and "400 will die" are the same programme. Most choose the certain option in the first wording and the gamble in the second.

### In finance
It is used to explain the *disposition effect* (selling winners too early and keeping losers), and the preference for assets with a small probability of a large gain. As the reference point is not given by the theory, it has to be assumed.

## Examples
The four problems of the course, with the 1992 parameters:

| Choice | Value of the gamble | Value of the certain option | Prediction |
|---|---|---|---|
| +4000 at 80 %, or +3000 | 898 | 1148 | certain |
| −4000 at 80 %, or −3000 | −2225 | −2583 | gamble |
| +10,000 at 0.01 %, or +2 | 12.0 | 1.8 | gamble |
| −10,000 at 0.01 %, or −2 | −12.9 | −4.1 | certain |

They coincide with the choices reported in the slides.

## See also
[[Expected utility]], [[Risk Aversion]], [[Utility function]], [[Efficient Market Hypothesis]], [[Decision Making Under Risk]], [[Investor Sentiment]]
