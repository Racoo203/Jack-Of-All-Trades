---
title: "Constantly Rebalanced Portfolio"
domain: "Finance & Markets"
course: "Portfolio Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
level: MSc
status: drafted
confidence: 0
source: canonical
source_ref: "Cover (1991), Universal Portfolios; Cover & Thomas, Elements of Information Theory, ch. 16"
tags: [mathematics-of-portfolios, portfolio-theory, online-learning]
---
## Definition
A **constantly rebalanced portfolio** (CRP) returns to the same proportions $b=(b_1,\dots,b_m)$, $b_i\ge0$, $\sum b_i=1$, at the start of each period. If $x_t$ is the vector of price relatives (final price over initial price) of period $t$, the wealth after $n$ periods, from 1, is
$$
S_n(b)=\prod_{t=1}^nb^Tx_t .
$$
Rebalancing is selling part of what has risen and buying what has fallen. In *buy and hold*, on the other hand, the proportions drift towards what has risen most.

It is not in the slides of MA311.

## Properties
### Optimal for i.i.d. returns
If the $x_t$ are i.i.d., the law of large numbers gives $\frac1n\ln S_n(b)\to W(b)=E[\ln b^Tx]$. The $b^*$ that maximises $W$ is the **growth-optimal** or log-optimal portfolio ([[Kelly Criterion & Risk Parity]]). No strategy that uses only the past exceeds its growth rate: at each step $E[\ln b_t^Tx_t\mid\text{past}]\le W(b^*)$.

### The best one beats the best share
$\max_bS_n(b)\ge\max_i\prod_tx_{t,i}$, because putting everything in $i$ is a particular CRP. It is known only in hindsight.

### Universal portfolio
Cover's algorithm uses at each step the average of all $b$, weighted by the wealth that each would have so far. It obtains, *without any assumption about prices*,
$$
\frac1n\ln\frac{\max_bS_n(b)}{\hat S_n}\le\frac{(m-1)\ln(n+1)}n\longrightarrow0 .
$$
It is a regret bound, of the same type as those of online learning. The constant is large for a realistic $m$ and $n$.

### When rebalancing is worth it
It gains when prices oscillate and come back, and loses against buy and hold when one asset rises steadily. The transaction costs grow with the frequency, and the formula ignores them. In practice it is done by calendar, or when a weight leaves a band.

## Examples
**The classic case.** Asset 1 is cash, $x=1$. Asset 2 alternately doubles and halves. Neither gains anything in the long run. With $b=(\tfrac12,\tfrac12)$, the factors are $\frac{1+2}2=1.5$ and $\frac{1+0.5}2=0.75$, and every two periods the wealth is multiplied by $1.125$. After 20 periods, $1.125^{10}=3.25$. Buy and hold ends at 1.

```python
import numpy as np
x = np.array([[1, 2], [1, .5]] * 10)
S = lambda b: np.prod(x @ np.array([1 - b, b]))
print([round(float(S(b)), 2) for b in (0, .25, .5, .75, 1)])
# [1.0, 2.45, 3.25, 2.45, 1.0]
```

## See also
[[Kelly Criterion & Risk Parity]], [[Diversification]], [[Markowitz model]], [[Portfolio expected return]], [[Expected utility]]
