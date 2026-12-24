---
title: "Tail Value at Risk"
domain: "Finance & Markets"
course: "Risk Measures"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 1 (Utility Theory and Investment Risk)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 1 slides (Risk Measures); standard risk-management definition"
tags: [mathematics-of-portfolios, risk-measures]
---
## Definition
The **Tail Value at Risk** at confidence $1-q$ is the mean loss in the worst fraction $q$ of cases. For a continuous return $X$ with $q$-quantile $t$:
$$
\operatorname{TVaR}=E[-X\mid X<t]=\operatorname{VaR}+\frac1q\,E[\max(t-X,0)].
$$
It is also called CVaR, conditional tail expectation or, in banking, *expected shortfall*.

> [!warning] The convention of the course
> MA311 calls TVaR the [[Expected shortfall]] with $L$ equal to the percentile, $E[\max(t-X,0)]$, without dividing by $q$ or adding the VaR. In its exam, use that one. Outside it, "TVaR" is the conditional mean.

## Properties
### Average of the VaRs
$$
\operatorname{TVaR}_q=\frac1q\int_0^q\operatorname{VaR}_p\,dp ,
$$
where $\operatorname{VaR}_p$ is the one that is exceeded with probability $p$. *Proof* (continuous case): with $u=F(x)$, $E[-X\,\mathbf 1\{X<t\}]=\int_0^q-F^{-1}(u)\,du$. $\blacksquare$ This formula is used as the definition when there are jumps, because then $P(X<t)$ may be different from $q$.

So $\operatorname{TVaR}\ge\operatorname{VaR}$ always.

### It is coherent
In particular it is subadditive: diversifying never increases it ([[Coherent Risk Measure]]). VaR does not guarantee it.

### Normal case
$$
\operatorname{TVaR}=-\mu+\sigma\,\frac{\varphi(z_q)}q .
$$
*Proof.* $E[Z\mid Z<z]=\frac1q\int_{-\infty}^zu\,\varphi(u)\,du=-\frac{\varphi(z)}q$, since $\varphi'=-u\varphi$. $\blacksquare$ At 97.5 % it is $-\mu+2.338\sigma$, almost the same as the 99 % VaR, $-\mu+2.326\sigma$.

### It can be minimised with linear programming
<!-- ADDED: canonical (Rockafellar and Uryasev), not in source notes -->
$\operatorname{TVaR}=\min_c\left\{c+\frac1qE[\max(-X-c,0)]\right\}$, and the minimum is reached at $c=\operatorname{VaR}$. With $N$ scenarios, the maxima become linear constraints ([[Risk-Averse Stochastic Programming]]).

### It needs more data
It is estimated with only the worst $qN$ observations, and it is sensitive to the largest of them. With 500 days and 2.5 %, that is 12 data.

## Examples
**Continuous** (course). $f(x)=0.00075\,(100-(x-5)^2)$ on $[-5,15]$, 95 %: VaR 2.293 and TVaR $2.293+\frac{0.0462}{0.05}=3.218$. On £100 million, £3.22 million. With the convention of the course, £46,200.

**Normal.** $N(8,8^2)$ %, 97.5 %, £200 million: VaR £15.36 million and TVaR $-8+2.338(8)=10.70$ %, £21.4 million.

**With jumps.** One loan loses 100 with probability 0.04. The worst 5 % contains the 4 % of loss and 1 % without loss: $\operatorname{TVaR}=\frac{0.04(100)+0.01(0)}{0.05}=80$, while the VaR is 0.

```python
import numpy as np
rng = np.random.default_rng(0)
x = rng.normal(8, 8, 1_000_000)
t = np.quantile(x, 0.025)
print(round(-t, 2), round(-x[x < t].mean(), 2))   # 7.67 10.72 (exact: 7.68 and 10.70)
```

## See also
[[Value at Risk]], [[Expected shortfall]], [[Coherent Risk Measure]], [[Risk-Averse Stochastic Programming]], [[Second-order stochastic dominance]]
