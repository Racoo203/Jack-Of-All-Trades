---
title: "Uniform distribution"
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
source_ref: "MA1001B Formulario Distribuciones Exponencial a Weibull (Excel y R); slides 1.10"
tags: [statistical-modeling, distributions, continuous-distributions]
---
## Definition
**Continuous uniform** on $[a,b]$, $a<b$: $X\sim U(a,b)$ with density

$$
f(x)=\begin{cases}\dfrac{1}{b-a}, & a\le x\le b,\\ 0, & \text{otherwise,}\end{cases}\qquad F(x)=\begin{cases}0, & x<a,\\ \dfrac{x-a}{b-a}, & a\le x\le b,\\ 1, & x>b.\end{cases}
$$

Every sub-interval of the same length has the same probability. The **discrete uniform** on $N$ values gives each probability $1/N$ (a fair die).

## Properties
### Moments
$E[X]=\int_a^b\frac{x}{b-a}dx=\frac{a+b}{2}$; $E[X^2]=\frac{a^2+ab+b^2}{3}$, so

$$
\operatorname{Var}(X)=\frac{(b-a)^2}{12}.
$$

For the discrete uniform on $\{1,\dots,N\}$: mean $(N+1)/2$, variance $(N^2-1)/12$.

### Standard uniform and simulation
$U(0,1)$ is what pseudo-random number generators produce (`runif` in R, `RAND()` in Excel). If $U\sim U(0,1)$ then $a+(b-a)U\sim U(a,b)$, and $F^{-1}(U)$ has any desired CDF $F$ ([[Inverse Transform Sampling]]). Conversely $F(X)\sim U(0,1)$ for continuous $X$ (the probability integral transform), which is why p-values are uniform under $H_0$ ([[P-value]]).

<!-- ADDED: canonical, not in source notes -->
### Maximum entropy and "no information"
Among densities on $[a,b]$ the uniform has maximum entropy, which is why it is used as a non-informative prior on a bounded parameter.

## Examples
A bus arrives uniformly between 0 and 20 minutes after you reach the stop: $P(\text{wait}>15)=5/20=0.25$, mean wait 10 min, standard deviation $20/\sqrt{12}=5.77$ min. In R: `1 - punif(15, 0, 20)`.

## See also
[[Inverse Transform Sampling]], [[Probability Density Function (PDF)]], [[Beta distribution]], [[Point estimation]]
