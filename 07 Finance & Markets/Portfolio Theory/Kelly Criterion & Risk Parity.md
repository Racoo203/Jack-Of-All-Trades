---
title: "Kelly Criterion & Risk Parity"
domain: "Finance & Markets"
course: "Portfolio Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
level: MSc
status: drafted
confidence: 0
source: canonical
source_ref: "Kelly (1956); Cover & Thomas, Elements of Information Theory, ch. 6; Maillard, Roncalli & Teïletche (2010)"
tags: [mathematics-of-portfolios, portfolio-theory, position-sizing]
---
## Definition
Two rules for deciding *how much* to invest. Neither is in the slides of MA311.

- **Kelly criterion**: choose the fraction of wealth that maximises the expected logarithm of wealth, which is the long-term growth rate.
- **Risk parity**: choose the weights so that all the assets contribute the same to the risk of the portfolio.

## Properties
### Kelly for a bet
A bet pays $b$ per unit with probability $p$ and loses the unit with probability $q=1-p$. On staking a fraction $f$ each time, the growth rate is
$$
g(f)=p\ln(1+bf)+q\ln(1-f),\qquad f^*=\frac{bp-q}b .
$$
*Proof.* $g'(f)=\frac{pb}{1+bf}-\frac q{1-f}=0$ gives $pb(1-f)=q(1+bf)$, so $f=\frac{pb-q}{b}$. $g$ is concave, so it is the maximum. $\blacksquare$ If $bp\le q$, do not bet.

### Why the logarithm
With i.i.d. bets, $\frac1n\ln\frac{W_n}{W_0}\to g(f)$ by the law of large numbers. If $g(f_1)>g(f_2)$, $f_1$ ends ahead with probability tending to 1. That does not mean that everyone should do it: it maximises [[Expected utility]] only for logarithmic utility ([[Relative Risk Aversion]] equal to 1).

### Kelly for assets
In continuous time with returns $\mu$, covariance $V$ and rate $r$, $g(w)=r+w^T(\mu-r\mathbf 1)-\frac12w^TVw$ and
$$
w^*=V^{-1}(\mu-r\mathbf 1).
$$
It is the [[Optimal risky portfolio]] with a definite leverage. With one asset, $w^*=\frac{\mu-r}{\sigma^2}$ and growth $r+\frac{S^2}2$, with $S$ the [[Sharpe ratio]].

### Too much is worse than too little
In that case $g(cw^*)-r=\big(c-\frac{c^2}2\big)S^2$. Half of Kelly ($c=\tfrac12$) keeps 75 % of the excess growth with half of the volatility. Double ($c=2$) leaves zero. As $\mu$ is not known exactly, a fraction is used.

### Risk parity
The deviation is distributed exactly between the assets:
$$
\sigma_P=\sum_iRC_i,\qquad RC_i=w_i\frac{\partial\sigma_P}{\partial w_i}=\frac{w_i(Vw)_i}{\sigma_P}.
$$
One looks for $w>0$ with all the $RC_i$ equal. It exists and is unique: with $V$ positive definite, $\frac12y^TVy-\sum_i\ln y_i$ is strictly convex, and at its minimum $y_i(Vy)_i=1$ for every $i$. Then one normalises, $w=y/\sum y_i$. $\blacksquare$

- If all the correlations are equal, $w_i\propto1/\sigma_i$.
- It does not use expected returns. It coincides with the tangency portfolio when all the correlations are equal and all the assets have the same Sharpe ratio, but not in general.
- It gives a lot to bonds, so it is usually leveraged to reach an acceptable return. That adds rate and funding risk.

## Examples
**Kelly.** $p=0.6$, even money: $f^*=0.2$ and $g=2.01\%$ per bet. With $f=0.4$, $g=-0.24\%$: it loses in the long run in spite of having the advantage.

**Risk parity.** The three shares of the [[Markowitz model]], with $\sigma=(6,3,15)$:

```python
import numpy as np
s = np.array([6, 3, 15]); V = np.array([[1,.5,.2],[.5,1,.4],[.2,.4,1]]) * np.outer(s, s)
y = 1 / s
for _ in range(200):                      # solves y_i (Vy)_i = 1 by coordinates
    for i in range(3):
        c = V[i] @ y - V[i, i] * y[i]
        y[i] = (-c + (c*c + 4*V[i, i])**.5) / (2*V[i, i])
w = y / y.sum(); sd = (w @ V @ w)**.5
print(w.round(3), (w * (V @ w) / sd).round(2), round(sd, 2))
# [0.309 0.563 0.128] [1.38 1.38 1.38] 4.14
```

## See also
[[Constantly Rebalanced Portfolio]], [[Optimal risky portfolio]], [[Portfolio variance]], [[Relative Risk Aversion]], [[Sharpe ratio]], [[Diversification]], [[Optimal Portfolio Choice under Expected Utility]]
