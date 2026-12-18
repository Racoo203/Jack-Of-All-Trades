---
title: "Geometric distribution"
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
source_ref: "MA1001B slides 1.5 Distribuciones Hipergeométrica, Binomial Negativa, Poisson; Formulario de la v.a. discreta"
tags: [statistical-modeling, distributions, discrete-distributions]
---
## Definition
In a sequence of independent [[Bernoulli distribution|Bernoulli($p$) trials]], let $X$ be the **number of trials up to and including the first success**. Then $X\sim\text{Geom}(p)$:

$$
P(X=x)=(1-p)^{x-1}p,\qquad x=1,2,3,\dots
$$

($x-1$ failures followed by one success). Notation: some texts, and R's `dgeom`, count failures before the first success, $Y=X-1\in\{0,1,\dots\}$; so in R $P(X=x)$ is `dgeom(x-1, p)`.

## Properties
### Tail and CDF
$P(X>x)=(1-p)^x$ (the first $x$ trials all fail), so $F(x)=1-(1-p)^x$.

### Mean and variance
$E[X]=\sum_{x\ge1}xq^{x-1}p=p\cdot\frac{1}{(1-q)^2}=\frac1p$, using $\sum_{x\ge1}xq^{x-1}=\frac{d}{dq}\frac{1}{1-q}$. Similarly $\operatorname{Var}(X)=\frac{1-p}{p^2}$.

### Memoryless
$P(X>s+t\mid X>s)=\frac{q^{s+t}}{q^s}=q^t=P(X>t)$: having already failed $s$ times does not change the waiting time ahead. It is the only memoryless discrete distribution on $\{1,2,\dots\}$, the discrete analogue of the [[Exponential distribution]].

### Special case
Geometric$(p)$ = [[Negative-Binomial distribution|Negative Binomial]]$(r=1,p)$.

## Examples
$p=0.2$: the first success on the third trial has probability $0.8^2(0.2)=0.128$; expected number of trials is $1/0.2=5$.

## See also
[[Negative-Binomial distribution]], [[Bernoulli distribution]], [[Exponential distribution]], [[Probability Mass Function (PMF)]]
