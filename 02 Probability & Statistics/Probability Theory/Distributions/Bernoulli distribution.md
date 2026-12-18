---
title: "Bernoulli distribution"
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
source_ref: "MA1001B slides 1.4 V.A. y Binomial"
tags: [statistical-modeling, distributions, discrete-distributions]
---
## Definition
A **Bernoulli trial** is a random experiment with exactly two outcomes, success and failure, with $P(\text{success})=p$. Its indicator $X$ ($1$ for success, $0$ for failure) has the **Bernoulli distribution**, $X\sim\text{Bernoulli}(p)$:

$$
P(X=x)=p^x(1-p)^{1-x},\qquad x\in\{0,1\},\ 0\le p\le1 .
$$

## Properties
### Moments
$E[X]=0(1-p)+1\cdot p=p$. Since $X^2=X$, $E[X^2]=p$ and $\operatorname{Var}(X)=p-p^2=p(1-p)$, largest at $p=\tfrac12$. The MGF is $M(t)=1-p+pe^t$.

### Building block
Sums and waiting times of independent Bernoulli($p$) trials generate the other discrete families: the number of successes in $n$ trials is [[Binomial distribution|Binomial]]$(n,p)$; the trial of the first success is [[Geometric distribution|Geometric]]$(p)$; the trial of the $r$-th success is [[Negative-Binomial distribution|Negative Binomial]]$(r,p)$. A sample proportion $\hat p$ is the mean of Bernoulli indicators, which is why the CLT makes it approximately Normal ([[Z-Test for Proportions]]).

### MLE
From $x_1,\dots,x_n$ i.i.d. Bernoulli($p$), the log-likelihood $\sum x_i\ln p+(n-\sum x_i)\ln(1-p)$ is maximised at $\hat p=\bar x$ ([[Maximum Likelihood Estimate]]).

## Examples
A component passes inspection with probability 0.95: $X\sim\text{Bernoulli}(0.95)$, $E[X]=0.95$, $\operatorname{Var}(X)=0.0475$.

## See also
[[Binomial distribution]], [[Geometric distribution]], [[Probability Mass Function (PMF)]], [[Z-Test for Proportions]]
