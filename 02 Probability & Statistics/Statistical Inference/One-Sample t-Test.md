---
title: "One-Sample t-Test"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Situación Problema"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 slides 1-4 Pruebas de hipótesis (remaches); Situación Problema handouts (IntConf media con Z y con T, PH de medias); Devore §7.3, §8.2"
tags: [statistical-analysis, hypothesis-testing, inference-for-means]
---
## Definition
Given a random sample $x_1,\dots,x_n$ from a population with unknown mean $\mu$, test $H_0:\mu=\mu_0$ against $H_1:\mu<\mu_0$, $\mu>\mu_0$ or $\mu\ne\mu_0$ with the statistic

$$
t^*=\frac{\bar x-\mu_0}{s/\sqrt n}\ \overset{H_0}{\sim}\ t_{n-1},
$$

where $s$ is the sample standard deviation. Assumption: the population is Normal (or $n$ is large enough for the [[Central Limit Theorem (CLT)]]). When $\sigma$ is known, the **one-sample z-test** uses $z^*=(\bar x-\mu_0)/(\sigma/\sqrt n)\sim N(0,1)$ instead.

The matching $100(1-\alpha)\%$ **confidence interval** is

$$
\bar x\pm t_{1-\alpha/2,\,n-1}\,\frac{s}{\sqrt n},
$$

with margin of error $E=t_{1-\alpha/2,\,n-1}\,s/\sqrt n$.

## Properties
### Distribution of the statistic
Under $H_0$ and normality, $t^*$ is exactly $t_{n-1}$ ([[Student's t distribution#The studentized mean]]); one degree of freedom is lost because $s$ is computed around $\bar x$. With $\sigma$ known, $\bar X$ is exactly Normal ([[Sampling Distribution of the Sample Mean]]), so $z^*\sim N(0,1)$.

### Z or t?
Strictly, $\sigma$ unknown means $t$ at every sample size; $t_{n-1}$ and $N(0,1)$ quantiles differ by less than 3% once $n\ge30$, which is why the course (and many texts) switch to $Z$ with $s$ for large samples. Using $t$ anyway is never wrong when the population is Normal.

### Rejection regions
At level $\alpha$: left-tailed, reject if $t^*<t_{\alpha,n-1}$; right-tailed, if $t^*>t_{1-\alpha,n-1}$; two-sided, if $\lvert t^*\rvert>t_{1-\alpha/2,n-1}$. Equivalently, reject if the [[P-value]] is below $\alpha$. The two-sided test rejects exactly when $\mu_0$ lies outside the $100(1-\alpha)\%$ interval ([[Confidence Interval#Duality with hypothesis testing]]).

### Robustness
Moderately robust to non-normality for symmetric populations; sensitive to strong skewness and outliers at small $n$, because $\bar x$ and $s$ are both pulled by extreme values.

### In R
`t.test(x, mu = mu0, alternative = "two.sided", conf.level = 0.95)` returns $t^*$, df, the p-value and the interval.

## Examples
**Interval.** Data $82, 66, 90, 84, 75, 88, 80, 94, 110, 91$ (Normal population assumed): $\bar x=86$, $s=11.84$, $n=10$. For 90% confidence, $t_{0.95,9}=1.833$, $E=1.833(11.84)/\sqrt{10}=6.864$, interval $[79.14,\ 92.86]$. Testing $H_0:\mu=80$ vs $\mu\ne80$ gives $t^*=1.60$, $p=0.144$: not significant, consistent with 80 lying inside the interval.

**Accept the rivet lot?** Strength has $\sigma=500$ (known) and should have $\mu=10000$. A sample of 120 rivets is tested at $\alpha=0.04$, $H_0:\mu=10000$ vs $H_1:\mu\ne10000$; critical values $\pm z_{0.98}=\pm2.054$, standard error $45.64$.
- $\bar x=9800$: $z^*=-4.38$, reject; rejecting the lot was right.
- $\bar x=9925$: $z^*=-1.64$, $p=0.10$, do not reject. Even one-sided ($H_1:\mu<10000$, critical value $-1.751$) the lot should not be rejected.

## See also
[[Sampling Distribution of the Sample Mean]], [[Student's t distribution]], [[P-value]], [[Classical Hypothesis Testing]], [[Confidence Interval]], [[Two-Sample t-Test]]
