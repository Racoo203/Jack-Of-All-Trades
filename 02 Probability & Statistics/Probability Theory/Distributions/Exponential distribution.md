---
title: Exponential distribution
domain: Probability & Statistics
course: Probability Theory
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 1 - Teoría de probabilidad"
unit: Distributions
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 1.7 Introducción a la variable continua. Distribución exponencial, 1.8; Formulario Distribuciones Exponencial a Weibull"
tags: [statistical-modeling, distributions, continuous-distributions]
---
## [[Probability Density Function (PDF)]]
$$
f(x | \lambda) = \begin{cases} 
	\lambda \exp(-\lambda x), & x \geq 0 \\ 
	0, & x<0
\end{cases} 
$$
$\lambda$ being the distribution's parameter. The exponential distribution support is $x \in [0, \infty)$.

## [[Cumulative Distribution Function (CDF)|Cumulative Distribution Function]]
$$
F(x | \lambda) = \begin{cases} 
	1 - \exp(-\lambda x), & x \geq 0 \\ 
	0, & x<0
\end{cases} 
$$

## Properties
### Mean and variance
$$
E[X]=\frac1\lambda,\qquad \operatorname{Var}(X)=\frac1{\lambda^2}.
$$
By parts, $E[X]=\int_0^\infty x\lambda e^{-\lambda x}dx=\big[-xe^{-\lambda x}\big]_0^\infty+\int_0^\infty e^{-\lambda x}dx=\frac1\lambda$, and $E[X^2]=\frac2{\lambda^2}$. Mean and standard deviation are equal. The MGF is $\frac{\lambda}{\lambda-t}$ for $t<\lambda$. It is the [[Gamma distribution]] with shape 1 and scale $\beta=1/\lambda$, and the [[Weibull distribution]] with shape 1.

### Waiting time in a Poisson process
If events occur as a [[Poisson Process]] with rate $\lambda$ per unit time, the waiting time $X$ until the next event satisfies $P(X>x)=P(\text{no events in }[0,x])=e^{-\lambda x}$, the [[Poisson distribution]] at 0. So $X\sim\text{Exp}(\lambda)$: the rate $\lambda$ counts events per unit time and $1/\lambda$ is the mean time between them.

### Memoryless property
$$
P(X>s+t\mid X>s)=\frac{e^{-\lambda(s+t)}}{e^{-\lambda s}}=e^{-\lambda t}=P(X>t).
$$
A unit that has survived to time $s$ is "as good as new": its hazard rate $f(x)/(1-F(x))=\lambda$ is constant. It is the only continuous distribution with this property, the continuous analogue of the [[Geometric distribution]]. It is a good model for failures caused by random shocks, a poor one for components that wear out (use the [[Weibull distribution]] then).

### Percentiles and estimation
Solving $F(x)=p$ gives $x_p=-\ln(1-p)/\lambda$; the median is $\ln2/\lambda<1/\lambda$ (right skew). From an i.i.d. sample the [[Maximum Likelihood Estimate]] is $\hat\lambda=1/\bar x$. In R: `pexp(x, lambda)`, `qexp(p, lambda)`.

## Examples
Calls arrive at 3 per hour. The time to the next call is $\text{Exp}(3)$ hours: $P(X\le10\text{ min})=1-e^{-3/6}=0.393$; mean wait 20 min. Having waited 15 min without a call, the chance of waiting at least 10 more minutes is still $e^{-0.5}=0.607$.

## See also
[[Poisson distribution]], [[Poisson Process]], [[Gamma distribution]], [[Weibull distribution]], [[Geometric distribution]], [[Hazard Function]]
