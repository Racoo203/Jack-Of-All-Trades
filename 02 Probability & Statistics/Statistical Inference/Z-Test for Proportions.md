---
title: "Z-Test for Proportions"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Situación Problema"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 2.8; MA1031 Situación Problema handouts 'Intervalo de confianza con Z para una proporción', 'Intervalo de diferencia de proporciones', 'PH de dos proporciones'; Devore §8.3, §9.4"
tags: [statistical-analysis, hypothesis-testing, inference-for-proportions]
---
## Definition
**One proportion.** $X\sim\text{Binomial}(n,p)$ counts successes; $\hat p=X/n$. For $H_0:p=p_0$:

$$
z^*=\frac{\hat p-p_0}{\sqrt{p_0(1-p_0)/n}}\ \overset{\text{approx}}{\sim}\ N(0,1),\qquad\text{CI: }\ \hat p\pm z_{1-\alpha/2}\sqrt{\frac{\hat p(1-\hat p)}{n}}.
$$

**Two independent proportions.** $\hat p_1=x_1/n_1$, $\hat p_2=x_2/n_2$. For $H_0:p_1=p_2$, with the pooled estimate $\bar p=\dfrac{x_1+x_2}{n_1+n_2}$:

$$
z^*=\frac{\hat p_1-\hat p_2}{\sqrt{\bar p(1-\bar p)\left(\frac1{n_1}+\frac1{n_2}\right)}},\qquad\text{CI for } p_1-p_2:\ (\hat p_1-\hat p_2)\pm z_{1-\alpha/2}\sqrt{\frac{\hat p_1(1-\hat p_1)}{n_1}+\frac{\hat p_2(1-\hat p_2)}{n_2}}.
$$

Conditions for the Normal approximation: expected successes and failures large in every group (the course asks for more than 10: $n\hat p>10$ and $n(1-\hat p)>10$; for the test, with $p_0$ or $\bar p$).

## Properties
### Why it works
$\hat p$ is a sample mean of Bernoulli(p) indicators, so $E[\hat p]=p$ and $\operatorname{Var}(\hat p)=p(1-p)/n$ ([[Sampling Distribution of the Sample Mean#Result 1: mean and standard error (any population)]]), and the [[Central Limit Theorem (CLT)]] gives approximate normality. For two independent samples the variances add.

### Null standard error vs interval standard error
The test computes the standard error **under $H_0$**: with $p_0$ for one sample, and with the pooled $\bar p$ for two (under $H_0$ both groups share one $p$, best estimated from all the data). The interval cannot assume $H_0$, so it uses each $\hat p_i$ separately. This is why test and interval can, in borderline cases, disagree slightly.

### Independence of the two samples
The two-sample formulas need independent groups. Two questions answered by the **same** respondents are paired data: the proportions are correlated and McNemar's test is the right tool. The course handout applies the two-proportion test to two questions from the same ENVIPE respondents (feeling safe at work vs trusting co-workers), which violates this assumption.

### Relation to chi-square
The two-sided two-proportion z-test is identical to the [[Chi-Square Test of Independence]] on the $2\times2$ table (without continuity correction): $(z^*)^2=\chi^2$ with 1 df.

### In R
`prop.test(x = c(x1, x2), n = c(n1, n2), correct = FALSE)` (reports $\chi^2=(z^*)^2$); `binom.test` for an exact one-sample test.

## Examples
ENVIPE survey: proportion who feel safe at work $\hat p_1=0.7136$ ($n_1=58383$); proportion who trust co-workers "a lot" or "some" $\hat p_2=0.7194$ ($n_2=57445$). Treated as independent, the pooled $z^*=-2.18$, two-sided $p=0.029$: "significant" at 5%, yet the difference is 0.6 percentage points. With samples this large almost any difference is significant; report the interval, not just the p-value (see [[P-value#What it is not]]). And, as noted above, the samples are not independent here.

<!-- ADDED: MA1001B (Statistical Modeling for Decision Making) example, slides 2.8 Pruebas de hipótesis dos poblaciones -->
**Phone use while driving, one-sided.** Of 120 male drivers 13 use the phone while driving ($\hat p_1=0.108$); of 135 female drivers, 25 ($\hat p_2=0.185$). Test $H_0:p_2=p_1$ against $H_1:p_2>p_1$ at $\alpha=0.05$. Pooled $\bar p=38/255=0.149$, $z^*=1.72$, one-sided p-value $=0.043<0.05$: reject, women's proportion is significantly higher. The class slide reports `prop.test`'s p-value $0.0854$, which is the **two-sided** value ($2\times0.043$, R's default `alternative = "two.sided"`); against the stated one-sided $H_1$ it would wrongly lead to not rejecting. Use `prop.test(c(25, 13), c(135, 120), alternative = "greater", correct = FALSE)`.

## See also
[[Chi-Square Test of Independence]], [[Central Limit Theorem (CLT)]], [[Binomial distribution]], [[Confidence Interval]], [[P-value]]
