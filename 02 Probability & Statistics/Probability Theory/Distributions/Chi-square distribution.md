---
title: "Chi-square distribution"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Situación Problema"
unit: "Distributions"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 Situación Problema handouts (Chi-independencia, intervalos de varianza); Devore §4.4, §6.4"
tags: [statistical-analysis, distributions, sampling-distributions]
---
## Definition
If $Z_1,\dots,Z_\nu$ are [[Independent and Identically Distributed (i.i.d)|i.i.d.]] standard Normal, then

$$
V=\sum_{i=1}^{\nu} Z_i^2\sim\chi^2_\nu ,
$$

the **chi-square distribution with $\nu$ degrees of freedom**. Its density is

$$
f(v)=\frac{1}{2^{\nu/2}\Gamma(\nu/2)}\,v^{\nu/2-1}e^{-v/2},\qquad v>0 ,
$$

i.e. $\chi^2_\nu=\text{Gamma}(\text{shape }\nu/2,\ \text{rate }1/2)$ (see [[Gamma distribution]]).

## Properties
### Moments
$E[V]=\nu$ and $\operatorname{Var}(V)=2\nu$, since $E[Z^2]=1$ and $E[Z^4]=3$ give $\operatorname{Var}(Z^2)=2$, and the $Z_i^2$ are independent. The distribution is right-skewed and approaches Normal as $\nu$ grows.

### Additivity
If $V_1\sim\chi^2_{\nu_1}$ and $V_2\sim\chi^2_{\nu_2}$ are independent then $V_1+V_2\sim\chi^2_{\nu_1+\nu_2}$ (immediate from the definition, or by multiplying MGFs $(1-2t)^{-\nu/2}$).

### Sample variance of a Normal sample
If $X_1,\dots,X_n$ are i.i.d. $N(\mu,\sigma^2)$ with sample variance $S^2=\frac{1}{n-1}\sum(X_i-\bar X)^2$, then

$$
\frac{(n-1)S^2}{\sigma^2}\sim\chi^2_{n-1},\qquad\text{independent of }\bar X .
$$

*Sketch.* $\sum (X_i-\mu)^2/\sigma^2\sim\chi^2_n$ splits as $\sum(X_i-\bar X)^2/\sigma^2+n(\bar X-\mu)^2/\sigma^2$; the second term is $\chi^2_1$, and an orthogonal change of variables (Helmert) shows the first is a sum of $n-1$ independent squared standard Normals, independent of $\bar X$ (Cochran's theorem). One degree of freedom is "used" by estimating $\mu$ with $\bar X$. $\square$

This result is the bridge to [[Student's t distribution]] (replace $\sigma$ by $S$) and to the [[F distribution]] (ratio of two sample variances), and it gives the CI for a variance: $\left[\frac{(n-1)s^2}{\chi^2_{1-\alpha/2,\,n-1}},\ \frac{(n-1)s^2}{\chi^2_{\alpha/2,\,n-1}}\right]$, with $\chi^2_{p,\nu}$ the $p$-quantile (`qchisq(p, nu)`).

### Large-sample count statistics
Pearson's statistic $\sum (O-E)^2/E$ for counts is approximately $\chi^2$ with (cells − 1 − estimated parameters) df when expected counts are not small. This is the basis of the [[Chi-Square Test of Independence]] and of the [[Chi-Square Uniformity Test for Random Number Generators]].

## Examples
With $\nu=1$, $P(V\le 3.841)=0.95$, matching $P(\lvert Z\rvert\le1.96)=0.95$ since $V=Z^2$. A $2\times3$ contingency table has $(2-1)(3-1)=2$ df, so the 5% critical value is `qchisq(0.95, 2)` $=5.991$.

## See also
[[Normal distribution]], [[Student's t distribution]], [[F distribution]], [[Gamma distribution]], [[Chi-Square Test of Independence]]
