---
title: "Chi-Square Goodness-of-Fit Test"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 2 - Inferencia estadística"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 2.9 Pruebas de hipótesis de homogeneidad, independencia y ajuste; Activity 2.9"
tags: [statistical-modeling, hypothesis-testing, categorical-data]
---
## Definition
A **multinomial experiment**: $n$ independent observations, each falling into one of $k$ categories. With observed counts $O_1,\dots,O_k$, test

$$
H_0: p_i=p_{i0}\ \ (i=1,\dots,k)\quad\text{("the population has the distribution I expect")}\qquad\text{vs}\qquad H_1:\text{it does not},
$$

using the expected counts $E_i=np_{i0}$ and Pearson's statistic

$$
\chi^2=\sum_{i=1}^k\frac{(O_i-E_i)^2}{E_i}\ \overset{H_0}{\approx}\ \chi^2_{k-1-m},
$$

where $m$ is the number of parameters of the hypothesised distribution estimated from the data ($m=0$ when $H_0$ fully specifies the $p_{i0}$). Reject for large values: the test is **right-tailed only**, since $\chi^2=0$ means perfect agreement.

## Properties
### Why chi-square
Under $H_0$, each $O_i$ is $\text{Bin}(n,p_{i0})$ ([[Multinomial distribution]]), and $(O_i-E_i)/\sqrt{E_i}$ is approximately standard Normal for large $n$. The squared terms are not independent (the counts sum to $n$), which costs one degree of freedom; each estimated parameter costs another. The result is approximately [[Chi-square distribution|chi-square]].

### Conditions
Expected counts large enough: the usual rule is every $E_i\ge5$ (merge adjacent categories otherwise). Observations independent. Counts, not percentages.

### Fitting a named distribution
To test, say, "the data are Poisson", estimate $\lambda$ by $\bar x$ ($m=1$), compute $E_i=nP(X=i)$ for the categories (with an open last class), and use $k-2$ df. For continuous distributions bin the data first; tests based on the CDF (Kolmogorov–Smirnov, Shapiro–Wilk for normality, see [[Graphical and Statistical Tests for Normality]]) usually have more power.

### Reading the result
A non-significant result means the data are compatible with $H_0$, not that $H_0$ is proven ([[P-value#What it is not]]); with small $n$ the test has little power. Large signed contributions $(O_i-E_i)/\sqrt{E_i}$ show which categories drive a rejection.

### Family
The same statistic with $E_{ij}=R_iC_j/n$ gives the [[Chi-Square Test of Independence]] and the test of homogeneity; applied to binned pseudo-random numbers with $p_{i0}=1/k$ it is the [[Chi-Square Uniformity Test for Random Number Generators]].

## Examples
**Shift preferences.** 119 workers chose among 7 shifts: $18, 12, 25, 23, 8, 19, 14$. $H_0$: all shifts equally likely, $E_i=119/7=17$. $\chi^2=12.94$ with 6 df; critical value `qchisq(0.95, 6)` $=12.59$, p-value $0.044$. Reject at 5%: there are preferences, driven mostly by shift 5 (8 vs 17) and shifts 3–4 (25, 23). In R: `chisq.test(c(18, 12, 25, 23, 8, 19, 14))`.

## See also
[[Chi-square distribution]], [[Multinomial distribution]], [[Chi-Square Test of Independence]], [[Chi-Square Uniformity Test for Random Number Generators]], [[P-value]]
