---
title: "Factor Analysis - Estimation Methods"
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
Methods for estimating the loading matrix $\mathbf L$ (and hence the communalities and $\boldsymbol\Psi$) of [[Factor Analysis - The Orthogonal Factor Model|the orthogonal factor model]]:
- **Principal Components method.** From the spectral decomposition $\Sigma=\lambda_1\mathbf{e}_1\mathbf{e}_1'+\cdots+\lambda_p\mathbf{e}_p\mathbf{e}_p' = \mathbf{LL}'$ with $\mathbf{L}=[\sqrt{\lambda_1}\mathbf{e}_1\ \cdots\ \sqrt{\lambda_p}\mathbf{e}_p]$, taking all $p$ factors reproduces $\Sigma$ exactly with $\boldsymbol\Psi=\mathbf{0}$ (impractical); truncating to the $m$ largest eigenvalues gives $\Sigma\approx\mathbf{L}_{(p\times m)}\mathbf{L}'+\boldsymbol\Psi$ with $\boldsymbol\Psi\approx\Sigma-\mathbf{LL}'$ and communalities $\hat h_i^2=\tilde\ell_{i1}^2+\cdots+\tilde\ell_{im}^2$. Advantage: always gives a solution. Disadvantage: not based on the factor model itself, so it can produce biased loading estimates (especially with low communalities).
- **Principal (Common) Factor method (PAF/PFA).** Iterative: start from an initial $\mathbf{L}_0$ (via PCA on the correlation matrix $R$), estimate $\boldsymbol\Psi$ from $R-\boldsymbol\Psi=\mathbf{LL}'$, re-estimate $\mathbf{L}$, and iterate to convergence — applies the PCA-like strategy but to a correlation matrix whose diagonal holds estimated communalities rather than $1$'s. Advantage: better estimates than the PCA method. Disadvantage: convergence is not guaranteed, especially in small samples.
- **Maximum Likelihood method.** Assumes $\mathbf{F}$ and $\boldsymbol\varepsilon$ jointly normal (so $\mathbf{X}-\boldsymbol\mu=\mathbf{LF}+\boldsymbol\varepsilon$ is normal too) and maximizes the multivariate normal likelihood over $\mathbf{L},\boldsymbol\Psi$ subject to $\mathbf{L}\boldsymbol\Psi^{-1}\mathbf{L}'=\boldsymbol\Delta$ (diagonal, for identifiability). Fit iteratively, increasing $m$ one factor at a time until satisfactory. Advantage: scale-invariant, asymptotically unbiased and efficient estimates, factors normally distributed, and a formal $\chi^2$ goodness-of-fit test is available for the chosen $m$. Disadvantage: convergence problems if multivariate normality fails.
- Other, less common: unweighted and generalized least squares.

## Properties
### Comparing the Principal Components and Maximum Likelihood methods
On the same dataset (Johnson & Wichern's Example 9.6, four track-and-field events), the Principal Components method explains more total variance ($0.76$ vs. $0.62$) and gives no specific variance above $0.4$ (high communalities across the board, small residual matrix $R=\mathbf{LL}'+\boldsymbol\Psi$ close to zero), while Maximum Likelihood explains less variance but reproduces the correlation matrix *better* (residual matrix closer to zero) and gives more interpretable, sharply-separated factors (e.g. splitting "running endurance" and "throwing strength" into distinct factors that PCA leaves partly mixed) — illustrating that the two methods can disagree on both the amount of variance explained and the interpretability of the result, and that a smaller residual matrix (not a larger proportion of variance explained) is the better indicator of model fit.

## See also
[[Factor Analysis - Number of Factors]], [[Factor Rotation]], [[Factor Analysis - Workflow]], [[Factor Analysis - The Orthogonal Factor Model]], [[Principal Component Analysis]], [[Spectral Theorem]]
