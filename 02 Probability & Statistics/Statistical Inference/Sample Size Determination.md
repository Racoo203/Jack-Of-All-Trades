---
title: "Sample Size Determination"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 2 - Inferencia estadística"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 2.3 Intervalos de confianza de una población (tamaño de la muestra y error máximo)"
tags: [statistical-modeling, estimation, confidence-intervals]
---
## Definition
In a [[Confidence Interval]] $\hat\theta\pm E$, the **maximum error** (margin of error) $E$ ties together three competing quantities: confidence level, precision (interval width $2E$) and sample size. **Sample size determination** solves the margin-of-error formula for $n$, so that the interval has a prescribed half-width $E$ at confidence $1-\alpha$.

**For a mean** (Normal population or large $n$, $\sigma$ known or estimated from a pilot sample): from $E=z_{1-\alpha/2}\,\sigma/\sqrt n$,

$$
n=\Big(\frac{z_{1-\alpha/2}\,\sigma}{E}\Big)^2 .
$$

**For a proportion**: from $E=z_{1-\alpha/2}\sqrt{p(1-p)/n}$,

$$
n=\frac{z_{1-\alpha/2}^2\,p(1-p)}{E^2}.
$$

Always round **up** to the next integer.

## Properties
### The trade-offs
$n$ grows like $1/E^2$: halving the error quadruples the sample. It grows with the confidence level through $z$ ($1.645$, $1.96$, $2.576$ for 90, 95, 99%) and with the population variability $\sigma$. Higher confidence and higher precision are bought with more data.

### Unknown $\sigma$ or $p$
For a proportion, $p(1-p)\le\tfrac14$ with equality at $p=\tfrac12$, so $n=z^2/(4E^2)$ is a **conservative** size that works whatever $p$ is. A prior estimate of $p$ (pilot study, past survey) gives a smaller $n$. For a mean, use a pilot standard deviation; since the interval will then use $t$ instead of $z$, a slightly larger $n$ is safer. Without any estimate, the course suggests stating $E$ as a multiple of $\sigma$ (e.g. $E=0.25\sigma$ gives $n=(1.96/0.25)^2=62$ at 95%).

<!-- ADDED: canonical, not in source notes -->
### Finite populations
When sampling without replacement from a population of size $N$, the required size shrinks to $n=\dfrac{n_0}{1+(n_0-1)/N}$, with $n_0$ the infinite-population size (the finite population correction of the [[Hypergeometric distribution]]).

### Precision is not accuracy
The formulas control random sampling error only. A biased sampling frame or non-response is not fixed by a larger $n$.

## Examples
- **Cough syrup**: alcohol content has $\sigma=2.48$ g. To estimate the mean within $E=1$ g at 95%: $n=(1.96\times2.48/1)^2=23.6$, so 24 bottles. (With the course's $n=20$ and $\bar x=8.6$, the 95% interval is $[7.51,\ 9.69]$.)
- **Opinion poll**: proportion within 3 points at 95% with no prior estimate: $n=1.96^2(0.25)/0.03^2=1067.1$, so 1068 people, the familiar "about a thousand" of national polls.

## See also
[[Confidence Interval]], [[Sampling Distribution of the Sample Mean]], [[Z-Test for Proportions]], [[One-Sample t-Test]], [[Point estimation]]
