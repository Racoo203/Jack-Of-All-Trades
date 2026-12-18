---
title: "Negative-Binomial distribution"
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
In independent [[Bernoulli distribution|Bernoulli($p$) trials]], let $X$ be the **number of trials needed to obtain the $r$-th success** (Pascal distribution). Then

$$
P(X=x)=\binom{x-1}{r-1}p^r(1-p)^{x-r},\qquad x=r,r+1,\dots
$$

The last trial must be the $r$-th success; the other $r-1$ successes are placed anywhere among the first $x-1$ trials. R's `dnbinom` counts failures $x-r$, so $P(X=x)$ is `dnbinom(x - r, r, p)`.

## Properties
### Sum of geometrics
$X=G_1+\cdots+G_r$, where $G_i$ is the number of trials between the $(i-1)$-th and $i$-th successes, i.i.d. [[Geometric distribution|Geometric($p$)]]. Hence

$$
E[X]=\frac rp,\qquad \operatorname{Var}(X)=\frac{r(1-p)}{p^2}.
$$

### Relation to the binomial
$P(X\le n)=P(\text{at least } r \text{ successes in } n \text{ trials})=P(\text{Bin}(n,p)\ge r)$: the binomial fixes the trials and counts successes; the negative binomial fixes the successes and counts trials.

### Overdispersed counts
In the "failures" parametrisation with non-integer $r$, it is the Poisson–Gamma mixture used for counts whose variance exceeds their mean ([[Mixed Poisson Distribution]]).

## Examples
$p=0.2$, $r=2$: the second success arrives exactly on trial 5 with probability $\binom41(0.2)^2(0.8)^3=0.0819$; on average it takes $2/0.2=10$ trials.

## See also
[[Geometric distribution]], [[Binomial distribution]], [[Mixed Poisson Distribution]], [[Poisson distribution]]
