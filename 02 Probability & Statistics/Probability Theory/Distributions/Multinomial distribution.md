---
title: "Multinomial distribution"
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
source_ref: "MA1001B syllabus 2.3, slides 1.6, 2.9 (experimentos multinomiales)"
tags: [statistical-modeling, distributions, discrete-distributions]
---
## Definition
Each of $n$ independent trials falls into exactly one of $k$ categories, category $i$ with probability $p_i$ ($\sum p_i=1$). The vector of counts $(X_1,\dots,X_k)$, $\sum X_i=n$, has the **multinomial distribution**:

$$
P(X_1=x_1,\dots,X_k=x_k)=\frac{n!}{x_1!\,x_2!\cdots x_k!}\,p_1^{x_1}p_2^{x_2}\cdots p_k^{x_k},\qquad \sum_i x_i=n .
$$

The coefficient counts the arrangements of $n$ outcomes with $x_i$ of type $i$ (permutations with repeated objects, [[Counting Techniques]]). With $k=2$ it is the [[Binomial distribution]].

## Properties
### Marginals and moments
Each count is binomial: $X_i\sim\text{Bin}(n,p_i)$ (lump the other categories into "failure"), so $E[X_i]=np_i$, $\operatorname{Var}(X_i)=np_i(1-p_i)$. Counts are negatively correlated, $\operatorname{Cov}(X_i,X_j)=-np_ip_j$ for $i\ne j$, because they compete for the same $n$ trials.

### Chi-square tests
Under $H_0:p_i=p_{i0}$, Pearson's $\sum_i(X_i-np_{i0})^2/(np_{i0})$ is approximately $\chi^2_{k-1}$ for large expected counts: the [[Chi-Square Goodness-of-Fit Test]]. Contingency tables are multinomial samples over the cells, giving the [[Chi-Square Test of Independence]].

## Examples
A fair die rolled 12 times: probability of exactly two of each face $=\frac{12!}{(2!)^6}(1/6)^{12}=0.0034$.

## See also
[[Binomial distribution]], [[Counting Techniques]], [[Chi-Square Goodness-of-Fit Test]], [[Dirichlet Distribution]], [[Joint distribution]]
