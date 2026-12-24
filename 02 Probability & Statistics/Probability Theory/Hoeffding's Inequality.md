---
title: "Hoeffding's Inequality"
domain: "Probability & Statistics"
course: "Probability Theory"
level: MSc
status: drafted
confidence: 0
source: canonical
tags: [probability, concentration]
---
## Definition
Let $X_1,\dots,X_n$ be [[Stochastic Independence|independent]] with $a_i\le X_i\le b_i$, and $S_n=\sum_iX_i$. For every $t>0$,

$$
P\big(S_n-E[S_n]\ge t\big)\le\exp\!\Big(-\frac{2t^2}{\sum_{i=1}^n(b_i-a_i)^2}\Big),
$$

and the two-sided version $P(\lvert S_n-E[S_n]\rvert\ge t)$ has the same bound times $2$. For the mean of $n$ variables in $[0,1]$ with common mean $\mu$,

$$
P\big(\lvert\bar X_n-\mu\rvert\ge\varepsilon\big)\le2e^{-2n\varepsilon^2}.
$$

It holds for every finite $n$ and needs only the range, not the variance or the shape of the distribution.

## Properties
### Hoeffding's lemma
**If $E[X]=0$ and $a\le X\le b$, then $E[e^{sX}]\le e^{s^2(b-a)^2/8}$ for all $s$.**

*Proof.* Let $\psi(s)=\ln E[e^{sX}]$. Then $\psi(0)=0$ and $\psi'(0)=E[X]=0$. The second derivative $\psi''(s)$ is the variance of $X$ under the reweighted distribution with density proportional to $e^{sx}$. That distribution still lives on $[a,b]$. Any variable in $[a,b]$ has variance at most $E\big[(X-\tfrac{a+b}2)^2\big]\le\frac{(b-a)^2}4$. Taylor's theorem gives $\psi(s)\le\frac{s^2}{2}\cdot\frac{(b-a)^2}{4}$. $\blacksquare$

### Proof of the inequality
For $s>0$, Markov's inequality applied to $e^{s(S_n-E[S_n])}$, then independence, then the lemma:

$$
P(S_n-E[S_n]\ge t)\le e^{-st}\prod_iE\big[e^{s(X_i-E[X_i])}\big]\le\exp\!\Big(-st+\tfrac{s^2}{8}\sum_i(b_i-a_i)^2\Big).
$$

The exponent is smallest at $s=4t/\sum_i(b_i-a_i)^2$, which yields the bound. Apply it to $-X_i$ for the other tail. $\blacksquare$

### Sample size and confidence radius
Setting $2e^{-2n\varepsilon^2}=\delta$ (range $[0,1]$):

$$
n\ge\frac{\ln(2/\delta)}{2\varepsilon^2},\qquad\varepsilon=\sqrt{\frac{\ln(2/\delta)}{2n}} .
$$

The second form is the exploration bonus idea behind [[UCB exploration]].

### Compared with Chebyshev
[[Chebyshev's Theorem]] gives a bound of order $1/(n\varepsilon^2)$ and needs only a finite variance. Hoeffding decays exponentially in $n$ and needs boundedness. If the variance is far below $(b-a)^2/4$, Hoeffding is loose, since it does not use the variance.

## Examples
Estimate a click probability to within $\varepsilon=0.05$ with 95% confidence: $n\ge\ln(40)/(2\times0.0025)=737.8$, so $738$ observations. Chebyshev with variance $\le1/4$ would ask for $0.25/(0.05\times0.0025)=2000$. The normal approximation asks for about $385$, but is only asymptotic.

## See also
[[Chebyshev's Theorem]], [[Law of Large Numbers]], [[Confidence Interval]], [[UCB exploration]], [[R-MAX]], [[Sample Complexity]], [[Central Limit Theorem (CLT)]]
