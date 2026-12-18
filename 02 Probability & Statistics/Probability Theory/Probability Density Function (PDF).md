---
title: "Probability Density Function (PDF)"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 1 - Teoría de probabilidad"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 1.7 Introducción a la variable continua, 1.10 Generalidades de una variable aleatoria continua; Formulario de la v.a. continua"
tags: [statistical-modeling, probability, random-variables]
---
## Definition
A [[Random Variable]] $X$ is **continuous** if there is a function $f\ge0$, its **probability density function** (fdp), such that for all $a\le b$

$$
P(a\le X\le b)=\int_a^b f(x)\,dx,\qquad\text{with}\qquad \int_{-\infty}^{\infty}f(x)\,dx=1 .
$$

Probabilities are **areas under the density**, not values of it.

## Properties
### Single points have probability zero
$P(X=a)=\int_a^af=0$, so for continuous variables $P(a<X<b)=P(a\le X\le b)$: unlike the discrete case, strict and non-strict inequalities give the same answer.

### $f$ is not a probability
$f(x)$ can exceed 1 (e.g. Uniform on $[0,\tfrac12]$ has $f=2$). It is probability **per unit length**: $P(x\le X\le x+\Delta x)\approx f(x)\Delta x$ for small $\Delta x$. Its units are the reciprocal of the units of $X$.

### Relation to the CDF
$F(x)=P(X\le x)=\int_{-\infty}^xf(t)\,dt$, and at every point where $f$ is continuous, $f(x)=F'(x)$ (fundamental theorem of calculus). See [[Cumulative Distribution Function (CDF)]].

### Moments and percentiles
$E[X]=\int xf(x)\,dx$, $E[h(X)]=\int h(x)f(x)\,dx$, $\operatorname{Var}(X)=\int(x-\mu)^2f(x)\,dx=E[X^2]-\mu^2$ ([[Expected Value]]). The $100p$-th **percentile** $\eta(p)$ solves $F(\eta(p))=p$; the median is $\eta(0.5)$. In R, `q*` functions return percentiles.

### A density from a histogram
A relative-frequency histogram with bar heights rescaled to (relative frequency)/(bin width) has total area 1; as $n$ grows and bins shrink it approaches the density, which is how the course motivates $f$.

### Named families
[[Uniform distribution]], [[Exponential distribution]], [[Gamma distribution]], [[Weibull distribution]], [[Normal distribution]], [[Lognormal distribution]], [[Beta distribution]], [[Chi-square distribution]], [[Student's t distribution]], [[F distribution]].

## Examples
$f(x)=\tfrac32x^2$ on $[-1,1]$ (0 elsewhere): $\int_{-1}^1\tfrac32x^2dx=1$. $P(0\le X\le\tfrac12)=\tfrac12x^3\big|_0^{1/2}=\tfrac1{16}$. $E[X]=0$ by symmetry, $E[X^2]=\int_{-1}^1\tfrac32x^4dx=\tfrac35$, so $\operatorname{Var}(X)=0.6$. $F(x)=\tfrac12(x^3+1)$ on $[-1,1]$; the 90th percentile solves $x^3=0.8$, $x=0.928$.

## See also
[[Probability Mass Function (PMF)]], [[Cumulative Distribution Function (CDF)]], [[Random Variable]], [[Expected Value]], [[Distribution of a Function of a Random Variable]]
