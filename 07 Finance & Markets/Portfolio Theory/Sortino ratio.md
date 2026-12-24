---
title: "Sortino ratio"
domain: "Finance & Markets"
course: "Portfolio Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
level: MSc
status: drafted
confidence: 0
source: canonical
source_ref: "Sortino & Price (1994), Performance Measurement in a Downside Risk Framework"
tags: [mathematics-of-portfolios, portfolio-theory, performance]
---
## Definition
The **Sortino ratio** compares the excess return over a target $T$ with the deviation **below** that target:
$$
\text{Sortino}=\frac{E[R]-T}{\sqrt{E[\max(T-R,0)^2]}}.
$$
$T$ is the minimum acceptable return: 0, the risk-free rate, or an obligation.

It is not in the slides of MA311, which cover the [[Sharpe ratio]] and the semi-variance separately.

## Properties
### Difference from Sharpe
The denominator does not penalise the results above $T$. The [[Sharpe ratio]] divides by the total deviation.

### Relation with semi-variance
If $T=\mu$, the denominator is the semi-deviation ([[Variance and semi-variance]]), but the numerator is 0. With another $T$ the denominator is the root of a lower partial moment around the target.

### How it is estimated
$$
\sqrt{\frac1N\sum_{i=1}^N\max(T-r_i,0)^2}
$$
divides by **all** the observations. A frequent error is to divide only by the number of those below $T$, or to take the standard deviation of the negative returns. Those versions do not measure how *often* there are losses.

### For symmetric returns it adds little
With normal returns and fixed $T$, it is an increasing function of $\frac{\mu-T}\sigma$, so it ranks the same as Sharpe with $R_F=T$. *Reason*: both numerator and denominator are $\sigma$ times a function of $k=\frac{\mu-T}\sigma$, and $E[\max(-k-Z,0)^2]$ decreases with $k$. $\blacksquare$

### Limits
It uses fewer data, so its error is greater, and it depends on $T$: two figures with different targets cannot be compared. Like Sharpe, it does not warn of losses that have not yet happened.

## Examples
The three assets of [[Variance and semi-variance]], all with mean 2.571, and $T=0$:

| | A | B | C |
|---|---|---|---|
| Downside deviation | 3.485 | 2.070 | 2.563 |
| Sortino | 0.738 | 1.242 | 1.003 |
| Mean / deviation (Sharpe with $R_F=0$) | 0.424 | 0.408 | 0.407 |

Sharpe puts A first, and Sortino puts it last. A has a loss of 9.

## See also
[[Sharpe ratio]], [[Variance and semi-variance]], [[Expected shortfall]], [[Shortfall probability]], [[Differential Sharpe ratio]]
