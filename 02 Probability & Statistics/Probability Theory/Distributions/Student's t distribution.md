---
title: "Student's t distribution"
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
source_ref: "MA1031 slides 1-3 and 1-4 (La t de Student); Devore §7.3"
tags: [statistical-analysis, distributions, sampling-distributions]
---
## Definition
If $Z\sim N(0,1)$ and $V\sim\chi^2_\nu$ are independent, then

$$
T=\frac{Z}{\sqrt{V/\nu}}\sim t_\nu ,
$$

**Student's t distribution with $\nu$ degrees of freedom** (gl, *grados de libertad*). Its density is

$$
f(t)=\frac{\Gamma\!\left(\frac{\nu+1}{2}\right)}{\sqrt{\nu\pi}\,\Gamma\!\left(\frac{\nu}{2}\right)}\left(1+\frac{t^2}{\nu}\right)^{-(\nu+1)/2},\qquad -\infty<t<\infty .
$$

Published in 1908 by W. S. Gosset under the pseudonym "Student", to do inference on a mean from small samples.

## Properties
### Shape and moments
Symmetric about 0 and bell-shaped, with **heavier tails** than $N(0,1)$ (polynomial rather than Gaussian decay). $E[T]=0$ for $\nu>1$ and $\operatorname{Var}(T)=\dfrac{\nu}{\nu-2}$ for $\nu>2$ (variance $>1$: the extra uncertainty of estimating $\sigma$). With $\nu=1$ it is the Cauchy distribution, which has no mean.

### Convergence to the Normal
As $\nu\to\infty$, $V/\nu\to1$ (law of large numbers, since $E[V/\nu]=1$ and $\operatorname{Var}(V/\nu)=2/\nu\to0$), so $T\to Z$ in distribution. Practically, $t$ quantiles approach $z$ quantiles: $t_{0.975,10}=2.228$, $t_{0.975,30}=2.042$, $z_{0.975}=1.960$.

### The studentized mean
For $X_1,\dots,X_n$ i.i.d. $N(\mu,\sigma^2)$,

$$
T=\frac{\bar X-\mu}{S/\sqrt n}\sim t_{n-1}.
$$

*Proof.* Write $T=\dfrac{(\bar X-\mu)/(\sigma/\sqrt n)}{\sqrt{\frac{(n-1)S^2/\sigma^2}{n-1}}}$. The numerator is $N(0,1)$ by [[Sampling Distribution of the Sample Mean]]; inside the root, $(n-1)S^2/\sigma^2\sim\chi^2_{n-1}$ and is independent of $\bar X$ ([[Chi-square distribution#Sample variance of a Normal sample]]). This is the definition with $\nu=n-1$. $\square$

Normality of the population is what makes this exact; for non-Normal data it holds approximately for large $n$.

### Where it appears in MA1031
[[One-Sample t-Test]] ($n-1$ df), [[Two-Sample t-Test]] ($n_1+n_2-2$ or Welch df), the test of $H_0:\rho=0$ in [[Pearson Correlation Coefficient]] ($n-2$ df), and the coefficient tests of [[Significance Tests for Regression Coefficients]] ($n-p-1$ df). The square of a $t_\nu$ variable is $F_{1,\nu}$ (see [[F distribution]]).

### Computing in R
`pt(t, nu)` = $P(T\le t)$; `qt(p, nu)` = the $p$-quantile. One-tailed p-values: `pt(t, nu)` (left) or `1 - pt(t, nu)` (right); two-tailed: `2*(1 - pt(abs(t), nu))`.

## Examples
Two-sided test at $\alpha=0.04$ with 8 df: critical values $\pm$`qt(0.98, 8)` $=\pm2.449$. An observed $t^*=6.027$ gives a p-value of `2*(1 - pt(6.027, 8))` $=0.00031$, so $H_0$ is rejected (the father–son correlation example in [[Pearson Correlation Coefficient]]).

## See also
[[Normal distribution]], [[Chi-square distribution]], [[F distribution]], [[One-Sample t-Test]], [[Confidence Interval]]
