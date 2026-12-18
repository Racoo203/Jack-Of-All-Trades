---
title: "Probability Mass Function (PMF)"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 1 - Teoría de probabilidad"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 1.4 V.A. y Binomial, 1.6 Generalización de la variable aleatoria discreta; Formulario de la v.a. discreta"
tags: [statistical-modeling, probability, random-variables]
---
## Definition
A [[Random Variable]] $X$ is **discrete** if it takes at most countably many values $D=\{x_1,x_2,\dots\}$ (its support). Its **probability mass function** (fmp, *función de masa de probabilidad*) is

$$
p(x)=P(X=x),\qquad x\in\mathbb R,
$$

and it must satisfy $p(x)\ge0$ and $\sum_{x\in D}p(x)=1$.

## Properties
### From PMF to probabilities
For any set $A$, $P(X\in A)=\sum_{x\in A\cap D}p(x)$. Inequalities matter for discrete variables: $P(X<3)=P(X\le2)$ but $P(X\le3)=P(X\le2)+p(3)$. The [[Cumulative Distribution Function (CDF)]] is the running sum $F(x)=\sum_{t\le x}p(t)$, a step function that jumps by $p(x)$ at each support point; conversely $p(x)=F(x)-F(x^-)$.

### Mean and variance
$\mu=E[X]=\sum_x x\,p(x)$ and $\sigma^2=\sum_x(x-\mu)^2p(x)=E[X^2]-\mu^2$ ([[Expected Value]]).

### Named families
Each is a PMF with parameters fixed by the experiment:

| Distribution | $X$ counts | PMF | $E[X]$ | $\operatorname{Var}(X)$ |
|---|---|---|---|---|
| [[Bernoulli distribution]] | success in one trial | $p^x(1-p)^{1-x}$, $x\in\{0,1\}$ | $p$ | $p(1-p)$ |
| [[Binomial distribution]] | successes in $n$ independent trials | $\binom nxp^x(1-p)^{n-x}$ | $np$ | $np(1-p)$ |
| [[Hypergeometric distribution]] | successes in $n$ draws without replacement | $\binom Mx\binom{N-M}{n-x}/\binom Nn$ | $nM/N$ | $n\frac MN\frac{N-M}{N}\frac{N-n}{N-1}$ |
| [[Geometric distribution]] | trials until first success | $(1-p)^{x-1}p$ | $1/p$ | $(1-p)/p^2$ |
| [[Negative-Binomial distribution]] | trials until $r$-th success | $\binom{x-1}{r-1}p^r(1-p)^{x-r}$ | $r/p$ | $r(1-p)/p^2$ |
| [[Poisson distribution]] | events at average rate $\lambda$ | $e^{-\lambda}\lambda^x/x!$ | $\lambda$ | $\lambda$ |

R's convention: `d*` is the PMF, `p*` the CDF, `q*` quantiles, `r*` simulation.

## Examples
$P(Y=y)=\binom2y/4$ for $y=0,1,2$ (number of heads in two fair tosses) gives $p=(1/4,1/2,1/4)$, $F(y)=0$ for $y<0$, $1/4$ on $[0,1)$, $3/4$ on $[1,2)$, $1$ for $y\ge2$; $E[Y]=1$, $\operatorname{Var}(Y)=1/2$.

## See also
[[Probability Density Function (PDF)]], [[Cumulative Distribution Function (CDF)]], [[Random Variable]], [[Expected Value]], [[Joint distribution]]
