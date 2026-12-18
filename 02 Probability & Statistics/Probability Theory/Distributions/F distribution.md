---
title: "F distribution"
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
source_ref: "MA1031 Situación Problema handouts (cociente de varianzas, ANOVA); Devore §9.5"
tags: [statistical-analysis, distributions, sampling-distributions]
---
## Definition
If $U\sim\chi^2_{\nu_1}$ and $V\sim\chi^2_{\nu_2}$ are independent, then

$$
F=\frac{U/\nu_1}{V/\nu_2}\sim F_{\nu_1,\nu_2},
$$

**Snedecor's F distribution** with $\nu_1$ numerator and $\nu_2$ denominator degrees of freedom (see [[Chi-square distribution]]). It lives on $(0,\infty)$ and is right-skewed.

## Properties
### Moments
$E[F]=\dfrac{\nu_2}{\nu_2-2}$ for $\nu_2>2$, close to 1: under a null hypothesis of "no difference" the two mean squares estimate the same variance, so their ratio hovers around 1.

### Reciprocal and quantile symmetry
$1/F\sim F_{\nu_2,\nu_1}$ (swap numerator and denominator in the definition). Hence the lower quantile satisfies

$$
F_{\alpha;\,\nu_1,\nu_2}=\frac{1}{F_{1-\alpha;\,\nu_2,\nu_1}},
$$

which is how printed tables give left-tail values. In R just use `qf(alpha, nu1, nu2)`.

### Link with t
If $T\sim t_\nu$ then $T^2\sim F_{1,\nu}$: $T^2=Z^2/(V/\nu)$ and $Z^2\sim\chi^2_1$. So a two-sided t-test on one coefficient and the F-test with one numerator df are the same test.

### Ratio of sample variances
For independent Normal samples of sizes $n_1,n_2$,

$$
\frac{S_1^2/\sigma_1^2}{S_2^2/\sigma_2^2}\sim F_{n_1-1,\,n_2-1},
$$

because each $(n_i-1)S_i^2/\sigma_i^2\sim\chi^2_{n_i-1}$. Under $H_0:\sigma_1^2=\sigma_2^2$ the statistic is just $S_1^2/S_2^2$; this is the [[F-Test for Equality of Variances]].

### Where it appears
Variance-ratio tests and intervals, [[One-Way ANOVA]] ($F=\text{MST}/\text{MSE}$ with $k-1$ and $n-k$ df), and the overall significance test of a regression ([[Significance Tests for Regression Coefficients]]). In ANOVA and regression the test is **always right-tailed**: only large ratios (between-group or model variability much larger than error variability) are evidence against $H_0$.

## Examples
`qf(0.95, 3, 20)` $=3.098$ is the 5% critical value for a one-way ANOVA with 4 groups and 24 observations; an observed $F=13.57$ has p-value $4.7\times10^{-5}$. Note `qf(0.975, 3, 20)` $=3.859$ would be the wrong cut-off there, because the test has only one tail.

## See also
[[Chi-square distribution]], [[Student's t distribution]], [[F-Test for Equality of Variances]], [[One-Way ANOVA]]
