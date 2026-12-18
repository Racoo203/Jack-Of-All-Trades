---
title: "Hypergeometric distribution"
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
source_ref: "MA1001B slides 1.5 Distribuciones Hipergeométrica, Binomial Negativa, Poisson; Formulario de la v.a. discreta"
tags: [statistical-modeling, distributions, discrete-distributions]
---
## Definition
A finite population of $N$ items contains $M$ successes and $N-M$ failures. Draw $n$ items **without replacement** (all $\binom Nn$ samples equally likely). The number of successes $X$ in the sample has the **hypergeometric distribution**:

$$
P(X=x)=\frac{\binom Mx\binom{N-M}{n-x}}{\binom Nn},\qquad \max(0,\,n-N+M)\le x\le\min(n,M).
$$

Favourable samples = (ways to pick $x$ of the $M$ successes) × (ways to pick $n-x$ of the $N-M$ failures). In R: `dhyper(x, M, N - M, n)`.

## Properties
### Mean and variance
With $p=M/N$:

$$
E[X]=n\frac MN=np,\qquad \operatorname{Var}(X)=n\frac MN\Big(1-\frac MN\Big)\frac{N-n}{N-1}.
$$

*Mean.* $X=\sum_{i=1}^nI_i$ where $I_i$ indicates a success on draw $i$; by symmetry each draw is a success with probability $M/N$, so $E[X]=nM/N$. The draws are dependent (negatively correlated), which produces the variance factor below.

### Finite population correction
$\frac{N-n}{N-1}<1$ is the **finite population correction**: sampling without replacement removes some uncertainty, so the variance is smaller than the binomial $np(1-p)$. When $n/N$ is small (rule of thumb $n/N\le0.05$) the correction is near 1 and $X\approx$ [[Binomial distribution|Bin]]$(n,M/N)$: drawing a few items from a huge lot is almost like drawing with replacement.

### Typical uses
Acceptance sampling (defectives in a sample from a lot), capture–recapture estimates of population size, card games, and Fisher's exact test for $2\times2$ tables.

## Examples
A lot of 20 parts has 5 defective; inspect 4 without replacement. $P(X=1)=\binom51\binom{15}3/\binom{20}4=0.470$. $E[X]=1$; $\operatorname{Var}(X)=4(0.25)(0.75)(16/19)=0.632$, against $0.75$ for the binomial approximation.

## See also
[[Binomial distribution]], [[Counting Techniques]], [[Probability Mass Function (PMF)]]
