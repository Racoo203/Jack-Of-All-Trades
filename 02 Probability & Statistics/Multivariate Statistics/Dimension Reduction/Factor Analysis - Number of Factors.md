---
title: "Factor Analysis - Number of Factors"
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
Rules for choosing how many common factors $m$ to keep in [[Factor Analysis - The Orthogonal Factor Model|the orthogonal factor model]].

## Properties
### Hypothesis test under Maximum Likelihood
$$
H_0: \Sigma = \mathbf{LL}'+\boldsymbol\Psi \quad (m \text{ factors suffice})
$$
Test statistic (with Bartlett's correction):
$$
\left[n-1-\frac{2p+4m+5}{6}\right]\ln\left(\frac{|\mathbf{LL}'+\boldsymbol\Psi|}{|S_n|}\right) \sim \chi^2_{\text{(df depending on }m,p)}
$$
This test is only available with the Maximum Likelihood method (see [[Factor Analysis - Estimation Methods]]).

### Kaiser's rule and the scree plot
**Kaiser's criterion** (most common in statistical packages): retain factors with eigenvalue $>1.0$ (i.e. each retained factor should explain at least as much variance as one original variable). Can under-detect the true number of factors when $p$ is small, and over-detect when $p$ is large. **Percentage of variance explained**: retain enough factors to explain a "sufficient" cumulative percentage; the **scree plot** (eigenvalues vs. factor number) looks for the "elbow" where the slope changes, suggesting the count of factors worth keeping.

## See also
[[Factor Analysis - Estimation Methods]], [[Factor Analysis - Workflow]], [[Factor Analysis - The Orthogonal Factor Model]], [[Principal Component Analysis]], [[Eigenvalues and Eigenvectors]]
