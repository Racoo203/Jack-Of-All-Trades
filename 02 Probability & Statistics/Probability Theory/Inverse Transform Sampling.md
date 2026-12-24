---
title: Inverse Transform Sampling
domain: Probability & Statistics
course: Probability Theory
level: MSc
status: drafted
confidence: 0
source: canonical
tags: [probability, simulation]
---
## Definition
A method to generate a draw from a distribution with [[Cumulative Distribution Function (CDF)]] $F$ using one uniform number. Define the **generalised inverse**

$$
F^{-1}(u)=\inf\{x:F(x)\ge u\},\qquad0<u<1 .
$$

**Algorithm.** Draw $U\sim U(0,1)$ and return $X=F^{-1}(U)$.

## Properties
### Correctness
For all $x$ and $u\in(0,1)$, $F^{-1}(u)\le x\iff u\le F(x)$.

*Proof.* If $u\le F(x)$, then $x$ belongs to the set $\{y:F(y)\ge u\}$, so its infimum is at most $x$. Conversely, $F$ is non-decreasing and right-continuous, so the infimum is attained: $F(F^{-1}(u))\ge u$. If $F^{-1}(u)\le x$, monotonicity gives $F(x)\ge F(F^{-1}(u))\ge u$. $\blacksquare$

Therefore $P(X\le x)=P(U\le F(x))=F(x)$. No continuity was assumed, so it works for discrete and mixed distributions as well.

### Discrete case
For values $x_1<x_2<\dots$ with probabilities $p_k$, return the first $x_k$ with $p_1+\dots+p_k\ge U$. A linear scan costs $O(K)$; [[Binary Search]] on the cumulative sums costs $O(\log K)$.

### Strengths and limits
- One uniform gives one draw, and the map is monotone. That makes it suitable for variance reduction: $F^{-1}(U)$ and $F^{-1}(1-U)$ are antithetic, that is, negatively correlated.
- It needs $F^{-1}$ in closed form or computed numerically. The normal has no elementary inverse, so approximations or other methods (Box–Muller, rejection) are used.
- It is one-dimensional. A vector is generated one coordinate at a time from conditional CDFs.

### Truncated distributions
To sample $X$ given $a<X\le b$, draw $U$ uniformly on $(F(a),F(b))$ and return $F^{-1}(U)$. No draws are rejected.

## Examples
**[[Exponential distribution]].** $F(x)=1-e^{-\lambda x}$, so $F^{-1}(u)=-\ln(1-u)/\lambda$. With $\lambda=2$ and $u=0.7$: $x=-\ln(0.3)/2=0.602$.

**[[Weibull distribution]]**, $F(x)=1-e^{-(x/\beta)^k}$: $F^{-1}(u)=\beta\,(-\ln(1-u))^{1/k}$.

**Discrete**, $P(X=0,1,2)=(0.5,0.3,0.2)$: $u=0.62$ falls in $(0.5,0.8]$, so $X=1$.

```python
import numpy as np

def exponential(lam, size, rng=np.random.default_rng(0)):
    return -np.log1p(-rng.random(size)) / lam
```

## See also
[[Cumulative Distribution Function (CDF)]], [[Uniform distribution]], [[Pseudorandom Number Generator]], [[Monte Carlo Method]], [[Discrete-Event Simulation of a Poisson Process]], [[Exponential distribution]]
