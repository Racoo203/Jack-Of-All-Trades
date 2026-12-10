---
title: "Kaiser-Meyer-Olkin (KMO) Index"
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
The **partial correlation** between $X_i,X_k$ measures their association after removing the shared influence of the other variables — e.g. controlling for $X_1$:
$$
r_{23.1} = \frac{r_{23}-r_{21}r_{31}}{\sqrt{1-r_{21}^2}\sqrt{1-r_{31}^2}}
$$
and generally $a_{ij}^* = -\dfrac{R_{ij}}{\sqrt{R_{ii}R_{jj}}} = -\dfrac{s^{ij}}{\sqrt{s^{ii}s^{jj}}}$, where $|R_{ij}|$ is the determinant of $R$ with row $i$/column $j$ removed and $s^{ij}$ is entry $(i,j)$ of $\Sigma^{-1}$. If variables genuinely share common factors, their *partial* correlations (controlling for everything else) should be low even though their *simple* correlations are high. The **Kaiser–Meyer–Olkin (KMO) index** formalizes this trade-off:
$$
KMO = \frac{\sum_i\sum_j r_{ij}^2}{\sum_i\sum_j r_{ij}^2 + \sum_i\sum_j (a_{ij}^*)^2} \in [0,1]
$$
Interpretation: $0.8\le KMO\le1$ high correlation (good for FA); $0.7\le KMO<0.8$ medium; $KMO\le0.5$ low (FA not advisable); values near $0$ indicate the partial correlations dominate the simple correlations, a sign of generalized correlation that is problematic for factor analysis. General rule of thumb: proceed with FA if $KMO>0.5$.

## Properties
It complements [[Bartlett's Test of Sphericity]]: Bartlett asks whether there is any correlation at all, KMO asks whether that correlation is shared (common factors) rather than pairwise.

## See also
[[Bartlett's Test of Sphericity]], [[Factor Analysis - Workflow]], [[Factor Analysis - The Orthogonal Factor Model]], [[Pearson Correlation Coefficient]]
