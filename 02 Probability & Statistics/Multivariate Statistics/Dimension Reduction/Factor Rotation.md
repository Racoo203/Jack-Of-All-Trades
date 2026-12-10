---
title: "Factor Rotation"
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
Exploiting the rotational ambiguity derived in [[Factor Analysis - The Orthogonal Factor Model]] ($\mathbf{L}^*=\mathbf{LT}$ for any orthogonal $\mathbf{T}$): rotation changes the loadings, the proportion of variance attributed to each factor, and hence the ease of interpretation, but leaves $\Sigma=\mathbf{LL}'+\boldsymbol\Psi$ unchanged. **Orthogonal rotations** keep factors uncorrelated: **Varimax** (the most-used method) maximizes the variance of the squared loadings within each factor, pushing loadings toward either very high or very low, which sharpens interpretation; **Quartimax** minimizes the number of factors needed to explain each variable; **Equimax** is a compromise between the two. **Oblique rotations** (e.g. Oblimin, Promax, Equamax) allow the resulting factors to be correlated — useful when the underlying constructs are plausibly related, at the cost of a more complex interpretation.

## See also
[[Factor Analysis - Estimation Methods]], [[Factor Analysis - Workflow]], [[Factor Analysis - The Orthogonal Factor Model]], [[Orthonormal Basis]]
