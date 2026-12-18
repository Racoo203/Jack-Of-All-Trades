---
title: "Cumulative Distribution Function (CDF)"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 1 - Teoría de probabilidad"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 1.6 and 1.10 (función de distribución)"
tags: [statistical-modeling, probability, random-variables]
---
## Definition
The **cumulative distribution function** (*función de distribución*) of any [[Random Variable]] $X$ is

$$
F(x)=P(X\le x),\qquad x\in\mathbb R .
$$

For a discrete $X$, $F(x)=\sum_{t\le x}p(t)$ ([[Probability Mass Function (PMF)]]); for a continuous $X$, $F(x)=\int_{-\infty}^x f(t)\,dt$ ([[Probability Density Function (PDF)]]).

## Properties
### Characterising properties
1. **Non-decreasing**: $x<y\Rightarrow F(x)\le F(y)$, since $\{X\le x\}\subseteq\{X\le y\}$.
2. **Limits**: $\lim_{x\to-\infty}F(x)=0$ and $\lim_{x\to\infty}F(x)=1$ (continuity of probability along decreasing/increasing sequences of events).
3. **Right-continuous**: $F(x)=\lim_{h\downarrow0}F(x+h)$.

Any function with these three properties is the CDF of some random variable. Unlike PMFs and densities, the CDF exists for every random variable, including mixed ones.

### Computing probabilities
$P(a<X\le b)=F(b)-F(a)$; $P(X>a)=1-F(a)$; $P(X=a)=F(a)-F(a^-)$, the jump at $a$ (zero for continuous variables, which have continuous $F$). For discrete $X$ on the integers, $P(a\le X\le b)=F(b)-F(a-1)$: the course's "at most", "fewer than", "at least" phrasing maps to $F(x)$, $F(x-1)$ and $1-F(x-1)$.

### Shape tells the type
Discrete: a step function, jumps of size $p(x)$ at support points. Continuous: continuous and, where differentiable, $F'=f$.

### Quantiles and simulation
The quantile function $F^{-1}(p)=\inf\{x:F(x)\ge p\}$ gives percentiles (R's `q*` functions), and if $U\sim\text{Uniform}(0,1)$ then $F^{-1}(U)$ has CDF $F$, the basis of [[Inverse Transform Sampling]].

## Examples
Exponential with rate $\lambda$: $F(x)=1-e^{-\lambda x}$ for $x\ge0$. With $\lambda=0.5$ per hour, $P(1<X\le3)=e^{-0.5}-e^{-1.5}=0.383$ and the median is $\ln2/0.5=1.386$ h.

## See also
[[Probability Mass Function (PMF)]], [[Probability Density Function (PDF)]], [[Random Variable]], [[Inverse Transform Sampling]]
