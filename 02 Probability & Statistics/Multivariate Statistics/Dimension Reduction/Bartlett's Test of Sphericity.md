---
title: "Bartlett's Test of Sphericity"
domain: "Probability & Statistics"
course: "Multivariate Statistics"
course_code: "MA2003B"
course_name: "Multivariate Data Analysis"
course_unit: "Módulo I, Unit 4 - Análisis Factorial"
unit: "Dimension Reduction"
level: BSc
status: drafted
confidence: 0
tags: [multivariate-data-analysis, dimensionality-reduction, interdependence-analysis]
---
## Definition
Tests whether the population correlation matrix is the identity (no correlation at all, in which case factor analysis is pointless):
$$
H_0: \Sigma=\Sigma_0 \text{ (diagonal, no correlation)} \qquad\text{vs.}\qquad H_1:\Sigma\neq\Sigma_0
$$
Test statistic:
$$
\chi^2_{\frac{p^2-p}{2}} = -2\left(1-\frac{2p+11}{6n}\right)\ln|R|
$$
where $|R|$ is the determinant of the sample correlation matrix, $p$ the number of variables, $n$ the number of observations, and $\frac{p^2-p}{2}$ the degrees of freedom. Since $|R|=\prod_i \lambda_i$ (product of $R$'s eigenvalues; see [[Matrix Algebra Foundations for Multivariate Analysis]]), $|R|$ near $1$ (near-identity $R$) gives $\ln|R|\approx 0$ (small statistic, fail to reject $H_0$ — factor analysis not warranted), while $|R|$ near $0$ (highly correlated variables) gives a large-magnitude negative $\ln|R|$ and hence a large statistic (reject $H_0$ — proceed with factor analysis).

## Properties
It is the first adequacy check in the [[Factor Analysis - Workflow|factor-analysis workflow]], usually reported together with the [[Kaiser-Meyer-Olkin (KMO) Index]].

## See also
[[Kaiser-Meyer-Olkin (KMO) Index]], [[Factor Analysis - Workflow]], [[Factor Analysis - The Orthogonal Factor Model]], [[Matrix Algebra Foundations for Multivariate Analysis]], [[Chi-square distribution]], [[Determinant]]
