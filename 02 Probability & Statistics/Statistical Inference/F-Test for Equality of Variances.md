---
title: "F-Test for Equality of Variances"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Situación Problema"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 Situación Problema handouts 'PH cociente de varianzas', 'Intervalo de confianza del cociente de varianzas'; Devore §9.5"
tags: [statistical-analysis, hypothesis-testing, inference-for-variances]
---
## Definition
Two independent random samples of sizes $n_1,n_2$ from **Normal** populations with variances $\sigma_1^2,\sigma_2^2$. To test $H_0:\sigma_1^2/\sigma_2^2=1$ against $H_1:\sigma_1^2/\sigma_2^2\ne1$ (or a one-sided alternative), use

$$
F^*=\frac{s_1^2}{s_2^2}\ \overset{H_0}{\sim}\ F_{n_1-1,\,n_2-1}.
$$

Two-sided at level $\alpha$: reject if $F^*<F_{\alpha/2;\,n_1-1,n_2-1}$ or $F^*>F_{1-\alpha/2;\,n_1-1,n_2-1}$, or if the [[P-value]] is below $\alpha$. The $100(1-\alpha)\%$ **confidence interval for the variance ratio** is

$$
\left[\ \frac{s_1^2/s_2^2}{F_{1-\alpha/2;\,n_1-1,n_2-1}},\ \ \frac{s_1^2/s_2^2}{F_{\alpha/2;\,n_1-1,n_2-1}}\ \right].
$$

## Properties
### Derivation
$(S_1^2/\sigma_1^2)/(S_2^2/\sigma_2^2)\sim F_{n_1-1,n_2-1}$ ([[F distribution#Ratio of sample variances]]). Under $H_0$ the unknown $\sigma$'s cancel, giving $F^*$. For the interval, start from $P\big(F_{\alpha/2}\le \frac{S_1^2/S_2^2}{\sigma_1^2/\sigma_2^2}\le F_{1-\alpha/2}\big)=1-\alpha$ and solve both inequalities for $\sigma_1^2/\sigma_2^2$; dividing by the larger quantile gives the lower bound. The test rejects at level $\alpha$ exactly when 1 is outside the interval.

### Not robust to non-normality
The F-test for variances is very sensitive to departures from normality, especially heavy tails: its actual Type I error can be far from $\alpha$ even for large samples, because the variance of $S^2$ depends on the population kurtosis. Large $n$ does **not** fix this (unlike tests on means, where the CLT helps). Levene's or the Brown–Forsythe test are the usual robust alternatives.

<!-- CORRECTED: the course handout says the test "is robust to the normality restriction when the sample is large"; changed because the F-test for variances is the textbook example of a non-robust test (its null distribution depends on the population kurtosis at every n). -->

### Role in the course
Used as a preliminary check to choose between the pooled and Welch versions of the [[Two-Sample t-Test]]. The same ratio-of-mean-squares idea underlies [[One-Way ANOVA]] and the overall regression F-test.

### In R
`var.test(x1, x2, ratio = 1, alternative = "two.sided", conf.level = 0.95)`.

## Examples
$n_1=31$, $s_1^2=50$; $n_2=25$, $s_2^2=24$; $F^*=2.083$ with $(30, 24)$ df. 95% interval: $[2.083/2.209,\ 2.083/0.468]=[0.943,\ 4.45]$, contains 1, so equal variances are not rejected at 5%. 90% interval: $[1.074,\ 3.932]$, excludes 1, rejected at 10%. The two-sided p-value is 0.069, which is why the decision flips between the two levels.

## See also
[[F distribution]], [[Two-Sample t-Test]], [[One-Way ANOVA]], [[Chi-square distribution]], [[Graphical and Statistical Tests for Normality]]
