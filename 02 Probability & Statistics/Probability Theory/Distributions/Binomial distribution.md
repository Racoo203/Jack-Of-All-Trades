---
title: "Binomial distribution"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 1 - Teoría de probabilidad"
unit: "Distributions"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 1.4 V.A. y Binomial, 1.6 Generalización de la v.a. discreta; Formulario de la v.a. discreta (Excel y R)"
tags: [statistical-modeling, distributions, discrete-distributions]
---
## Definition
Perform $n$ **independent** [[Bernoulli distribution|Bernoulli trials]], each with the same success probability $p$ (equivalently, sample $n$ items with replacement or from an effectively infinite population). The number of successes $X$ has the **binomial distribution**, $X\sim\text{Bin}(n,p)$:

$$
P(X=x)=b(x;n,p)=\binom nx p^x(1-p)^{n-x},\qquad x=0,1,\dots,n .
$$

The factor $\binom nx$ counts the orderings of $x$ successes among $n$ trials ([[Counting Techniques]]); each ordering has probability $p^xq^{n-x}$, $q=1-p$, by independence.

## Properties
### It is a PMF
$\sum_x\binom nxp^xq^{n-x}=(p+q)^n=1$ by the binomial theorem.

### Mean $np$, variance $np(1-p)$
*Direct proof of the mean* (the course's derivation). The $x=0$ term vanishes; using $x\binom nx=n\binom{n-1}{x-1}$,

$$
E[X]=\sum_{x=1}^n n\binom{n-1}{x-1}p^xq^{n-x}=np\sum_{y=0}^{n-1}\binom{n-1}{y}p^yq^{(n-1)-y}=np(p+q)^{n-1}=np,
$$

with $y=x-1$. *Shorter*: $X=\sum_{i=1}^nX_i$ with $X_i$ i.i.d. Bernoulli($p$), so $E[X]=np$ and, by independence, $\operatorname{Var}(X)=np(1-p)$. The MGF is $(1-p+pe^t)^n$.

### Shape and approximations
Symmetric when $p=\tfrac12$, right-skewed for $p<\tfrac12$. For large $n$ with $np$ and $n(1-p)$ both large (rules of thumb: $>5$ or $>10$), $X\approx N(np,np(1-p))$ by the [[Central Limit Theorem (CLT)]]. For large $n$ and small $p$ with $np=\lambda$ moderate, $X\approx$ [[Poisson distribution|Poisson]]$(\lambda)$. Sampling **without** replacement from a finite population gives the [[Hypergeometric distribution]] instead.

### Reading the question
"Fewer than 3": $P(X\le2)$; "at most 3": $P(X\le3)$; "at least 3": $1-P(X\le2)$; "exactly 3": $P(X=3)$. In R `dbinom(x, n, p)` and `pbinom(x, n, p)`; in Excel `BINOM.DIST(x, n, p, FALSE/TRUE)`.

## Examples
20% of parts are defective; inspect $n=10$. $P(X=3)=\binom{10}{3}0.2^3\,0.8^7=0.2013$; $P(X\le2)=0.6778$; $E[X]=2$, $\operatorname{Var}(X)=1.6$.

## See also
[[Bernoulli distribution]], [[Hypergeometric distribution]], [[Poisson distribution]], [[Negative-Binomial distribution]], [[Multinomial distribution]], [[Normal distribution]]
