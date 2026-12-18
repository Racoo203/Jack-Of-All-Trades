---
title: "Weibull distribution"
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
$X$ has the **Weibull distribution** with shape $\alpha>0$ and scale $\beta>0$ if

$$
f(x;\alpha,\beta)=\frac{\alpha}{\beta^\alpha}\,x^{\alpha-1}e^{-(x/\beta)^\alpha},\qquad F(x)=1-e^{-(x/\beta)^\alpha},\qquad x\ge0 .
$$

In R: `pweibull(x, alpha, beta)` (shape first, then scale). With a minimum life $\gamma>0$ (three-parameter Weibull), $X-\gamma$ is Weibull: replace $x$ by $x-\gamma$. Named after W. Weibull (1951); standard in **reliability engineering** for times to failure, fatigue and material wear.

## Properties
### Moments

$$
E[X]=\beta\,\Gamma\!\Big(1+\frac1\alpha\Big),\qquad \operatorname{Var}(X)=\beta^2\Big[\Gamma\!\Big(1+\frac2\alpha\Big)-\Gamma\!\Big(1+\frac1\alpha\Big)^2\Big],
$$

from $E[X^k]=\beta^k\Gamma(1+k/\alpha)$ via the substitution $u=(x/\beta)^\alpha$ (see [[Gamma distribution]] for $\Gamma$).

### Hazard rate: the reason it is used
The hazard (instantaneous failure rate) is

$$
h(x)=\frac{f(x)}{1-F(x)}=\frac{\alpha}{\beta}\Big(\frac x\beta\Big)^{\alpha-1}.
$$

$\alpha<1$: decreasing hazard (infant mortality, early defects); $\alpha=1$: constant hazard, the [[Exponential distribution]] with mean $\beta$; $\alpha>1$: increasing hazard (wear-out). This one-parameter control over ageing is why it is fitted to failure data (see [[Hazard Function]] in survival analysis).

### Relation to other distributions
$\alpha=1$ is exponential and $\alpha=2$ is the Rayleigh distribution. For $\alpha\approx3.6$ the shape is close to symmetric and resembles a Normal, but the [[Normal distribution]] is not a special case (Weibull variables are non-negative).

<!-- CORRECTED: MA1001B slide 1.8 says the exponential and the normal are "particular cases" of the Weibull; changed because only the exponential (α = 1) is. A Weibull with α ≈ 3.6 merely looks roughly Normal. -->

If $X$ is Weibull then $(X/\beta)^\alpha$ is Exponential(1), and the minimum of $n$ i.i.d. Weibull($\alpha,\beta$) variables is Weibull($\alpha$, $\beta n^{-1/\alpha}$): the "weakest link" property behind its use for material strength.

## Examples
A bearing's life (thousands of hours) is Weibull with $\alpha=2$, $\beta=100$. $P(X>150)=e^{-(1.5)^2}=0.105$; mean life $100\,\Gamma(1.5)=88.6$; the hazard grows linearly in $x$ (wear-out).

## See also
[[Exponential distribution]], [[Gamma distribution]], [[Hazard Function]], [[Extreme Value Theory]], [[Probability Density Function (PDF)]]
