---
title: "Probability of ruin"
domain: "Finance & Markets"
course: "Actuarial Science"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 6 (Ruin Theory)"
unit: "Risk Theory"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 6 slides (Ruin theory); problem sheet 7"
tags: [mathematics-of-portfolios, ruin-theory, actuarial]
---
## Definition
For the [[Surplus Process]] $U(t)=u+ct-S(t)$, ruin occurs the first time that $U(t)<0$. The **probability of ruin** is

| | Any time | Checked only at $h,2h,\dots$ |
|---|---|---|
| Infinite horizon | $\psi(u)=P(U(t)<0\text{ for some }t>0)$ | $\psi_h(u)$ |
| Horizon $t$ | $\psi(u,t)=P(U(s)<0\text{ for some }0<s\le t)$ | $\psi_h(u,t)$ |

## Properties
### Orderings
- $\psi(u,t)$ increases with $t$ and tends to $\psi(u)$.
- All decrease on increasing $u$.
- $\psi_h(u)\le\psi(u)$ and $\psi_h(u,t)\le\psi(u,t)$: checking less often misses ruins that recover.

*Reason*: in each case the event of one side contains that of the other.

### Lundberg's inequality
If $c>\lambda m_1$ and the amounts have an [[Adjustment coefficient]] $R>0$, the positive root of $\lambda M_X(R)=\lambda+cR$, then
$$
\psi(u)\le e^{-Ru}.
$$
The proof is in [[Lundberg's inequality]].

### Without loading, ruin is certain
If $c\le\lambda m_1$, $\psi(u)=1$ for every $u$: the average drift is negative or zero.

### Exact case: exponential claims
With mean $m$ and $c=(1+\theta)\lambda m$,
$$
\psi(u)=\frac1{1+\theta}\,e^{-Ru},\qquad R=\frac{\theta}{(1+\theta)m}.
$$
For any distribution of the amounts, $\psi(0)=\frac1{1+\theta}$, without its shape mattering.

*Derivation of $R$.* $M_X(R)=\frac1{1-mR}$. The equation $\lambda\left(\frac1{1-mR}-1\right)=cR$ gives $\frac{\lambda m}{1-mR}=c=(1+\theta)\lambda m$, so $1-mR=\frac1{1+\theta}$. $\blacksquare$

### What reduces it
More capital $u$, more loading $\theta$, less variable claims, or [[Reinsurance]], which lowers the risk but also the net premium: there is an optimum level. Raising $\lambda$ and $c$ in the same proportion does not change $\psi(u)$. It only accelerates the clock, though it does raise $\psi(u,t)$.

## Examples
**Exponential** (course). $\lambda=10$, mean claim 500, $c=10{,}000$, $u=1000$. $\theta=1$, $R=\frac{1}{2\cdot500}=0.001$. Lundberg gives $\psi\le e^{-1}=0.368$, and the exact value is $\frac12e^{-1}=0.184$.

```python
import numpy as np
rng = np.random.default_rng(0)
lam, m, c, u, M = 10, 500, 10_000, 1000, 40_000
T = rng.exponential(1/lam, (M, 400)); X = rng.exponential(m, (M, 400))
low = (u + np.cumsum(c*T - X, axis=1)).min(axis=1)     # ruin only happens at a claim
print(round((low < 0).mean(), 3))   # 0.185
```

## See also
[[Ruin Theory]], [[Surplus Process]], [[Adjustment coefficient]], [[Lundberg's inequality]], [[Aggregate claims process]], [[Reinsurance]]
