---
title: "Poisson distribution"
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
source_ref: "MA1001B slides 1.5 Distribuciones Hipergeométrica, Binomial Negativa, Poisson, 1.8 (procesos de Poisson); Formulario de la v.a. discreta"
tags: [statistical-modeling, distributions, discrete-distributions]
---
## Definition
$X$ has the **Poisson distribution** with mean $\lambda>0$ if

$$
P(X=x)=\frac{e^{-\lambda}\lambda^x}{x!},\qquad x=0,1,2,\dots
$$

It counts events occurring at an average rate in a fixed interval of time, length, area or volume. In a [[Poisson Process|Poisson process]] with rate $\lambda_0$ per unit, the count in an interval of length $t$ is Poisson with $\lambda=\lambda_0t$, and counts in disjoint intervals are independent.

## Properties
### It is a PMF
$\sum_x e^{-\lambda}\lambda^x/x!=e^{-\lambda}e^{\lambda}=1$ (Taylor series of $e^\lambda$).

### Mean = variance = $\lambda$
$E[X]=\sum_{x\ge1}x\frac{e^{-\lambda}\lambda^x}{x!}=\lambda\sum_{x\ge1}\frac{e^{-\lambda}\lambda^{x-1}}{(x-1)!}=\lambda$. Likewise $E[X(X-1)]=\lambda^2$, so $\operatorname{Var}(X)=\lambda^2+\lambda-\lambda^2=\lambda$. The MGF is $e^{\lambda(e^t-1)}$. Count data with variance well above the mean (overdispersion) point instead to the [[Negative-Binomial distribution]] or a [[Mixed Poisson Distribution]].

### Limit of the binomial (law of rare events)
If $X_n\sim\text{Bin}(n,p_n)$ with $np_n=\lambda$ fixed, then $P(X_n=x)\to e^{-\lambda}\lambda^x/x!$:

$$
\binom nx\Big(\frac\lambda n\Big)^x\Big(1-\frac\lambda n\Big)^{n-x}=\frac{\lambda^x}{x!}\cdot\underbrace{\frac{n(n-1)\cdots(n-x+1)}{n^x}}_{\to1}\cdot\underbrace{\Big(1-\frac\lambda n\Big)^{n}}_{\to e^{-\lambda}}\cdot\underbrace{\Big(1-\frac\lambda n\Big)^{-x}}_{\to1}.
$$

So many independent opportunities, each with a small chance, give Poisson counts.

### Additivity
Independent $X_i\sim\text{Poisson}(\lambda_i)$ sum to $\text{Poisson}(\sum\lambda_i)$ (multiply MGFs; see [[Convolution]]).

### Link to continuous waiting times
In a Poisson process the time to the next event is [[Exponential distribution|Exponential]]$(\lambda_0)$ and the time to the $\alpha$-th event is [[Gamma distribution|Gamma]]: $P(T_\alpha>t)=P(\text{fewer than } \alpha \text{ events in } [0,t])$.

## Examples
Customers arrive at a till at 7 per hour on average. In a given hour: $P(X=5)=e^{-7}7^5/5!=0.128$; $P(X\le3)=0.082$; $P(X>8)=1-P(X\le8)=0.271$. In R: `dpois(5, 7)`, `ppois(3, 7)`, `1 - ppois(8, 7)`.

## See also
[[Poisson Process]], [[Binomial distribution]], [[Exponential distribution]], [[Gamma distribution]], [[Mixed Poisson Distribution]], [[Poisson Model for Mortality]]
