---
title: "Two-Sample t-Test"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Situación Problema"
level: BSc
status: seeding
confidence: 0
source: mixed
source_ref: "MA1031 Situación Problema handout 'Intervalos de diferencia de medias con T Student'; Devore §9.1–9.2"
tags: [statistical-analysis, hypothesis-testing, inference-for-means]
---
## Definition
Two **independent** random samples, of sizes $n_1,n_2$, from Normal populations with means $\mu_1,\mu_2$ and unknown standard deviations. The point estimator of $\mu_1-\mu_2$ is $\bar x_1-\bar x_2$, and inference uses

$$
t^*=\frac{(\bar x_1-\bar x_2)-\Delta_0}{S_{\bar x_1-\bar x_2}},\qquad \text{CI: } (\bar x_1-\bar x_2)\pm t_{1-\alpha/2,\,\nu}\,S_{\bar x_1-\bar x_2},
$$

for $H_0:\mu_1-\mu_2=\Delta_0$ (usually 0). The standard error $S_{\bar x_1-\bar x_2}$ and the degrees of freedom $\nu$ depend on whether the variances can be taken as equal.

**Equal variances ($\sigma_1=\sigma_2$), pooled test:**

$$
S_p^2=\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2},\qquad S_{\bar x_1-\bar x_2}=S_p\sqrt{\frac1{n_1}+\frac1{n_2}},\qquad \nu=n_1+n_2-2 .
$$

**Unequal variances, Welch's test:**

$$
S_{\bar x_1-\bar x_2}=\sqrt{\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}},\qquad \nu=\frac{\left(\frac{s_1^2}{n_1}+\frac{s_2^2}{n_2}\right)^2}{\frac{(s_1^2/n_1)^2}{n_1-1}+\frac{(s_2^2/n_2)^2}{n_2-1}}\quad\text{(Welch–Satterthwaite)}.
$$

## Properties
### Why the pooled statistic is exactly t
With $\sigma_1=\sigma_2=\sigma$: $\bar X_1-\bar X_2\sim N\big(\mu_1-\mu_2,\ \sigma^2(1/n_1+1/n_2)\big)$ by independence, and $\big[(n_1-1)S_1^2+(n_2-1)S_2^2\big]/\sigma^2\sim\chi^2_{n_1+n_2-2}$ by additivity of independent chi-squares ([[Chi-square distribution#Additivity]]), independent of the means. Dividing the standardized difference by $\sqrt{\chi^2/\nu}$ gives $t_{n_1+n_2-2}$, and $\sigma$ cancels. $S_p^2$ is the df-weighted average of the two sample variances.

### Welch is approximate
With $\sigma_1\ne\sigma_2$ there is no exact t statistic (the Behrens–Fisher problem). Welch matches the first two moments of the variance estimate to a scaled chi-square, giving the non-integer $\nu$ above; $\min(n_1,n_2)-1\le\nu\le n_1+n_2-2$. The course handout rounds $\nu$ down to an integer, which is slightly conservative; R uses the fractional value.

### Choosing pooled or Welch
The course procedure first checks equality of variances with the [[F-Test for Equality of Variances]] (or its interval: if 1 is inside, pool). A common modern alternative is to use Welch by default: it loses almost nothing when the variances are equal and protects the Type I error rate when they are not, especially with unequal $n$.

<!-- UNVERIFIED: the course handout requires "n ≤ 40 in each sample" for using t; this is a course heuristic, not a condition of the test (t is exact for Normal populations at any n, and for large samples z and t agree). Check against the course's own formula sheet. -->

### Independence is essential
These formulas assume the two samples are independent. Before/after measurements on the same units, or two answers by the same respondents, are **paired**: analyse the differences $d_i=x_{1i}-x_{2i}$ with a [[One-Sample t-Test]].

### In R
`t.test(x1, x2, var.equal = TRUE)` (pooled) or `t.test(x1, x2)` (Welch, the default); `var.test(x1, x2)` for the variance check.

## Examples
Summary data: $n_1=31$, $\bar x_1=100$, $s_1^2=50$; $n_2=25$, $\bar x_2=94$, $s_2^2=24$.
- **95%, pooled** (the 95% variance-ratio interval $[0.943,\ 4.45]$ contains 1): $S_p=6.200$, $S_{\bar x_1-\bar x_2}=1.667$, $t_{0.975,54}=2.005$, $E=3.342$, so $\mu_1-\mu_2\in[2.66,\ 9.34]$.
- **90%, Welch** (the 90% variance-ratio interval $[1.074,\ 3.932]$ excludes 1): $S_{\bar x_1-\bar x_2}=1.604$, $\nu=52.9$ (52 after rounding down), $E=1.675\times1.604=2.69$, so $\mu_1-\mu_2\in[3.31,\ 8.69]$.

Both intervals exclude 0: the means differ significantly. Note that the "equal variances?" decision flipped just by moving from 95% to 90% confidence; the variance-ratio p-value is 0.069, a borderline case where defaulting to Welch avoids the issue.

## See also
[[One-Sample t-Test]], [[F-Test for Equality of Variances]], [[Student's t distribution]], [[One-Way ANOVA]], [[P-value]]
