---
title: "Gamma distribution"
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
source_ref: "MA1001B slides 1.8 Distribuciones Gamma y Weibull; Formulario Distribuciones Exponencial a Weibull (Excel y R)"
tags: [statistical-modeling, distributions, continuous-distributions]
---
## Definition
The **gamma function** extends the factorial: for $\alpha>0$,

$$
\Gamma(\alpha)=\int_0^\infty x^{\alpha-1}e^{-x}\,dx,
$$

with $\Gamma(\alpha+1)=\alpha\Gamma(\alpha)$ (integrate by parts), $\Gamma(n)=(n-1)!$ for integers, and $\Gamma(\tfrac12)=\sqrt\pi$. So $x!=\Gamma(x+1)$ is a smooth curve through the factorials, which is how the course motivates continuous analogues of discrete counts.

$X$ has the **gamma distribution** with shape $\alpha>0$ and scale $\beta>0$ if

$$
f(x)=\frac{1}{\beta^\alpha\Gamma(\alpha)}\,x^{\alpha-1}e^{-x/\beta},\qquad x>0 .
$$

Notation: the course uses the scale $\beta$; R uses the rate $1/\beta$, so $P(X\le x)$ is `pgamma(x, alpha, 1/beta)` (or `pgamma(x, shape = alpha, scale = beta)`).

## Properties
### It is a density
Substituting $u=x/\beta$: $\int_0^\infty x^{\alpha-1}e^{-x/\beta}dx=\beta^\alpha\Gamma(\alpha)$.

### Mean and variance

$$
E[X]=\alpha\beta,\qquad \operatorname{Var}(X)=\alpha\beta^2 .
$$

$E[X]=\frac{1}{\beta^\alpha\Gamma(\alpha)}\int_0^\infty x^{\alpha}e^{-x/\beta}dx=\frac{\beta^{\alpha+1}\Gamma(\alpha+1)}{\beta^\alpha\Gamma(\alpha)}=\alpha\beta$; similarly $E[X^2]=\alpha(\alpha+1)\beta^2$. MGF: $(1-\beta t)^{-\alpha}$ for $t<1/\beta$.

### Waiting time in a Poisson process
If events occur as a Poisson process with rate $\lambda$, the waiting time $T_\alpha$ until the $\alpha$-th event (integer $\alpha$) is Gamma($\alpha$, $\beta=1/\lambda$): $\beta$ is the mean time between events. *Proof.* $P(T_\alpha>t)=P(N(t)<\alpha)=\sum_{k=0}^{\alpha-1}e^{-\lambda t}(\lambda t)^k/k!$; differentiating in $t$ telescopes to $\lambda^\alpha t^{\alpha-1}e^{-\lambda t}/(\alpha-1)!$. (Integer-shape gamma is also called the Erlang distribution.)

### Special cases and additivity
$\alpha=1$: [[Exponential distribution]] with mean $\beta$. $\alpha=\nu/2$, $\beta=2$: [[Chi-square distribution]] with $\nu$ df. Independent Gamma($\alpha_i$, $\beta$) with a common scale sum to Gamma($\sum\alpha_i$, $\beta$). The gamma is the [[Conjugate prior]] for a Poisson rate.

## Examples
A radioactive source emits particles as a Poisson process at 15 per minute. The time $T$ to the second emission is Gamma($\alpha=2$, $\beta=1/15$ min). $P(T\le5\text{ s})=P(T\le\tfrac1{12}\text{ min})=1-e^{-1.25}(1+1.25)=0.355$; in R `pgamma(5/60, 2, 15)`.

## See also
[[Exponential distribution]], [[Poisson distribution]], [[Poisson Process]], [[Chi-square distribution]], [[Weibull distribution]], [[Beta distribution]]
