---
title: Lognormal distribution
domain: Probability & Statistics
course: Probability Theory
unit: Distributions
level: MSc
status: drafted
confidence: 0
source: canonical
tags: [probability, distributions]
---
## Definition
$X>0$ is **lognormal**, $X\sim LN(\mu,\sigma^2)$, if $\ln X\sim N(\mu,\sigma^2)$ (see [[Normal distribution]]). Equivalently $X=e^{\mu+\sigma Z}$ with $Z\sim N(0,1)$. Its density is

$$
f(x)=\frac{1}{x\,\sigma\sqrt{2\pi}}\exp\!\Big(-\frac{(\ln x-\mu)^2}{2\sigma^2}\Big),\qquad x>0 .
$$

$\mu$ and $\sigma^2$ are the mean and variance of $\ln X$, **not** of $X$.

## Properties
### Density and CDF
$F(x)=P(\ln X\le\ln x)=\Phi\!\big(\tfrac{\ln x-\mu}{\sigma}\big)$. Differentiating gives $f$; the factor $1/x$ is the derivative of $\ln x$. See [[Distribution of a Function of a Random Variable]].

### Moments
For every real $r$, the normal [[Moment Generating Function]] gives

$$
E[X^r]=E[e^{r\ln X}]=e^{r\mu+r^2\sigma^2/2}.
$$

Hence

$$
E[X]=e^{\mu+\sigma^2/2},\qquad \mathrm{Var}(X)=(e^{\sigma^2}-1)\,e^{2\mu+\sigma^2}.
$$

All moments exist, but $E[e^{tX}]=\infty$ for every $t>0$, so there is no moment generating function around $0$.

### Mode, median, mean
$$
\underbrace{e^{\mu-\sigma^2}}_{\text{mode}}<\underbrace{e^{\mu}}_{\text{median}}<\underbrace{e^{\mu+\sigma^2/2}}_{\text{mean}} .
$$

The median follows from $F(e^\mu)=\Phi(0)=\tfrac12$. For the mode, set the derivative of $\ln f=-\ln x-\frac{(\ln x-\mu)^2}{2\sigma^2}+c$ to zero: $\ln x=\mu-\sigma^2$. The order shows the right skew.

### Closed under products
If $X_i\sim LN(\mu_i,\sigma_i^2)$ are independent, then $\prod_iX_i\sim LN(\sum\mu_i,\sum\sigma_i^2)$, because logs add. Likewise $1/X\sim LN(-\mu,\sigma^2)$. A **sum** of lognormals is *not* lognormal. By the [[Central Limit Theorem (CLT)]] applied to logs, products of many positive factors are approximately lognormal. This is one reason for its use for prices, sizes and incomes.

### Hazard
The hazard rate rises from $0$ to a peak and then falls back to $0$, which suits risks that are highest some time after the start. See [[Parametric Survival Models]].

## Examples
$\mu=0$, $\sigma=0.5$: mode $e^{-0.25}=0.779$, median $1$, mean $e^{0.125}=1.133$, variance $(e^{0.25}-1)e^{0.25}=0.365$.

**Back-transforming a log regression.** If $\ln Y\mid x\sim N(\hat m,s^2)$, then $e^{\hat m}$ estimates the *median* of $Y$. For the mean, multiply by $e^{s^2/2}$. Forgetting this underestimates totals.

## See also
[[Normal distribution]], [[Geometric Brownian Motion]], [[Terminal Share Price Distribution]], [[Parametric Survival Models]], [[Regression with Transformed Variables]], [[Distribution of a Function of a Random Variable]], [[Accumulated Value under Random Interest Rates]]
