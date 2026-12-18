---
title: "Normal distribution"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Módulo 1 - Prolegómenos y correlación"
unit: "Distributions"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 slides 1-2 La función de densidad y la distribución Normal; Devore §4.1–4.3"
tags: [statistical-analysis, distributions, normal]
---
## Definition
A continuous [[Random Variable]] $X$ has the **Normal (Gaussian) distribution** with mean $\mu\in\mathbb{R}$ and standard deviation $\sigma>0$, written $X\sim N(\mu,\sigma^2)$, if its density is

$$
f(x)=\frac{1}{\sigma\sqrt{2\pi}}\exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right),\qquad -\infty<x<\infty .
$$

Probabilities are areas under the curve, $P(a\le X\le b)=\int_a^b f(x)\,dx$. The case $\mu=0,\ \sigma=1$ is the **standard Normal** $Z\sim N(0,1)$, with CDF $\Phi(z)$ and density $\varphi(z)$.

Notation: MA1031 (and R) parametrize by the standard deviation, $N(\mu,\sigma)$ and `pnorm(x, mu, sigma)`; most texts, and this note, write the variance, $N(\mu,\sigma^2)$.

## Properties
### Shape and moments
Symmetric about $\mu$ (mean = median = mode), bell-shaped, inflection points at $\mu\pm\sigma$, tails decaying like $e^{-x^2/2\sigma^2}$. $E[X]=\mu$ and $\operatorname{Var}(X)=\sigma^2$ (see [[Expected Value]]); the density integrates to 1 because $\int_{-\infty}^{\infty}e^{-z^2/2}dz=\sqrt{2\pi}$ (square the integral and switch to polar coordinates).

### Standardization
If $X\sim N(\mu,\sigma^2)$ then $Z=\dfrac{X-\mu}{\sigma}\sim N(0,1)$.

*Proof.* $P(Z\le z)=P(X\le \mu+\sigma z)=\int_{-\infty}^{\mu+\sigma z}\frac{1}{\sigma\sqrt{2\pi}}e^{-(x-\mu)^2/2\sigma^2}dx$; substituting $u=(x-\mu)/\sigma$, $dx=\sigma\,du$, gives $\int_{-\infty}^{z}\frac{1}{\sqrt{2\pi}}e^{-u^2/2}du=\Phi(z)$. $\square$

So $P(X\le x)=\Phi\big((x-\mu)/\sigma\big)$: every Normal probability is a standard Normal probability, and $z$ counts **how many standard deviations** $x$ lies from the mean. The area within $k$ standard deviations does not depend on $\mu,\sigma$:

$$
P(\lvert X-\mu\rvert<k\sigma)=2\Phi(k)-1\approx 0.683,\ 0.954,\ 0.997\quad(k=1,2,3).
$$

### Linear combinations
If $X\sim N(\mu,\sigma^2)$ then $aX+b\sim N(a\mu+b,a^2\sigma^2)$; if $X_1,\dots,X_n$ are independent with $X_i\sim N(\mu_i,\sigma_i^2)$ then $\sum a_iX_i\sim N\big(\sum a_i\mu_i,\sum a_i^2\sigma_i^2\big)$. (Proof via the MGF $M(t)=e^{\mu t+\sigma^2t^2/2}$: MGFs of independent variables multiply; see [[Moment generating function]].) In particular the sample mean of a Normal sample is exactly Normal, the base of [[Sampling Distribution of the Sample Mean]].

### Role in regression
The linear model $Y=\beta_0+\beta_1x+\varepsilon$ assumes $\varepsilon\sim N(0,\sigma^2)$ independently, which makes $Y\mid x\sim N(\beta_0+\beta_1x,\sigma^2)$ and gives the t and F tests of [[Significance Tests for Regression Coefficients]] their exact distributions. Normality of residuals is checked in [[Residual Analysis]].

### Computing in R
`pnorm(x, mu, sigma)` returns $P(X\le x)$ (area to the left); `qnorm(p, mu, sigma)` returns the $x$ with area $p$ to its left; `dnorm` is the density.

## Examples
**IQ-style scores.** $X\sim N(100,15^2)$. $P(X\le 70)=\Phi(-2)=0.0228$. The central 95% runs from `qnorm(0.025,100,15)` $=70.60$ to `qnorm(0.975,100,15)` $=129.40$, i.e. $\mu\pm1.96\sigma$. The lowest 5% lies below $100-1.645(15)=75.33$.

**Which machine?** Corks are usable if the diameter is in $[2.9,3.1]$ cm. Machine 1: $N(3,\,0.1^2)$ gives $P=\Phi(1)-\Phi(-1)=0.683$. Machine 2: $N(3.04,\,0.02^2)$ gives $P=\Phi(3)-\Phi(-7)\approx0.9987$. The off-centre but precise machine wins.

## See also
[[Central Limit Theorem (CLT)]], [[Sampling Distribution of the Sample Mean]], [[Chi-square distribution]], [[Student's t distribution]], [[The Multivariate Normal Distribution]], [[Lognormal distribution]], [[Graphical and Statistical Tests for Normality]]
