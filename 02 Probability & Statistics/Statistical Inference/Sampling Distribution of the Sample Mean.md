---
title: "Sampling Distribution of the Sample Mean"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Módulo 1 - Prolegómenos y correlación"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 slides 1-2 La Normal como distribución de la media muestral, 1-4 Pruebas de hipótesis; Devore §5.3–5.4"
tags: [statistical-analysis, sampling-distributions, foundations]
---
## Definition
A **statistic** is a function of the sample (e.g. $\bar x$, $s$); a **parameter** is a summary of the population (e.g. $\mu$, $\sigma$). Because a different random sample gives a different value, a statistic is itself a [[Random Variable]], and its distribution over all possible samples of size $n$ is its **sampling distribution**.

For a random sample $X_1,\dots,X_n$ ([[Independent and Identically Distributed (i.i.d)|i.i.d.]]) from a population with mean $\mu$ and standard deviation $\sigma$, the **sample mean** is $\bar X=\frac1n\sum_{i=1}^n X_i$. Three things are wanted about it: its expected value, its spread, and the shape of its distribution.

## Properties
### Result 1: mean and standard error (any population)

$$
\mu_{\bar X}=E[\bar X]=\mu,\qquad \sigma_{\bar X}=\operatorname{SD}(\bar X)=\frac{\sigma}{\sqrt n}.
$$

*Proof.* By linearity of [[Expected Value]], $E[\bar X]=\frac1n\big(E[X_1]+\cdots+E[X_n]\big)=\frac1n(n\mu)=\mu$. Using $\operatorname{Var}(aX)=a^2\operatorname{Var}(X)$ and, for independent variables, $\operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)$:

$$
\operatorname{Var}(\bar X)=\frac{1}{n^2}\operatorname{Var}(X_1+\cdots+X_n)=\frac{1}{n^2}\,n\sigma^2=\frac{\sigma^2}{n}.\qquad\square
$$

$\sigma/\sqrt n$ is the **standard error** of the mean. It shrinks with $n$, but only like $1/\sqrt n$: four times the data halves the error. Result 1 uses only independence and finite variance, not normality.

### Result 2: Normal population ⇒ $\bar X$ exactly Normal
If $X_i\sim N(\mu,\sigma^2)$ then $\bar X\sim N(\mu,\sigma^2/n)$ for **every** $n$, because a linear combination of independent Normals is Normal ([[Normal distribution#Linear combinations]]).

<!-- CORRECTED: the MA1031 slide states as a theorem that for any random sample with mean μ and variance σ², X̄ "has a Normal distribution" with mean μ and variance σ²/n; changed because exact normality needs a Normal population (Result 2). For other populations the mean and variance are right (Result 1) but normality only holds approximately for large n (Result 3). -->

### Result 3: any population, large $n$ ⇒ $\bar X$ approximately Normal
If the population shape is unknown or not Normal but $\sigma<\infty$, the [[Central Limit Theorem (CLT)]] gives

$$
Z=\frac{\bar X-\mu}{\sigma/\sqrt n}\ \xrightarrow{d}\ N(0,1),\qquad\text{so}\qquad \bar X\ \overset{\text{approx}}{\sim}\ N\!\left(\mu,\ \frac{\sigma^2}{n}\right).
$$

The course uses $n\ge30$ as the threshold. That is a rule of thumb: for nearly symmetric populations far fewer suffice; for strongly skewed ones (e.g. incomes) more are needed.

### Which distribution to use for inference on $\mu$

| Population | $\sigma$ | $n$ | Standardized $\bar X$ |
|---|---|---|---|
| Normal | known | any | $Z=(\bar X-\mu)/(\sigma/\sqrt n)\sim N(0,1)$ |
| Normal | unknown | any | $T=(\bar X-\mu)/(S/\sqrt n)\sim t_{n-1}$ |
| unknown | known or unknown | large | approximately $N(0,1)$ (with $S$ in place of $\sigma$) |
| non-Normal | unknown | small | neither; use a nonparametric method |

The $t$ row is [[Student's t distribution#The studentized mean]]; the table is the basis of the [[One-Sample t-Test]] and of the [[Confidence Interval]] for a mean.

## Examples
**Rivets.** Breaking strength is $N(10000,\ 500^2)$ lb/in². Probability of being within 100 units of the mean:

- One rivet: $P(\lvert X-\mu\rvert<100)=P(\lvert Z\rvert<0.2)=0.1585$ (100 is 0.2 SD).
- Mean of $n=120$: $\sigma_{\bar X}=500/\sqrt{120}=45.64$, so $z=100/45.64=2.19$ and $P=0.9715$.
- Mean of $n=15$: $\sigma_{\bar X}=129.1$, $z=0.775$, $P=0.5614$.

Same interval, very different probabilities: averaging concentrates the distribution. The follow-up hypothesis test (is the lot's mean really 10 000?) is worked in [[One-Sample t-Test]].

## See also
[[Central Limit Theorem (CLT)]], [[Normal distribution]], [[Student's t distribution]], [[Point estimation]], [[Confidence Interval]], [[One-Sample t-Test]]
