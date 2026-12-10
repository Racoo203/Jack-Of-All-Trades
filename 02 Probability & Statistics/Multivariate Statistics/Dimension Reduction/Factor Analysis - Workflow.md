---
title: "Factor Analysis - Workflow"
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
Fitting [[Factor Analysis - The Orthogonal Factor Model|the orthogonal factor model]] $\Sigma=\mathbf{LL}'+\boldsymbol\Psi$ to data proceeds in phases: (1) verify the assumption that variables are correlated enough to justify factor analysis ([[Bartlett's Test of Sphericity]], [[Kaiser-Meyer-Olkin (KMO) Index]]); (2) estimate the loading matrix $\mathbf{L}$ (and hence the communalities) via one of several [[Factor Analysis - Estimation Methods|estimation methods]]; (3) decide the [[Factor Analysis - Number of Factors|optimal number of factors]] $m$; (4) [[Factor Rotation|rotate]] $\mathbf{L}$ to ease interpretation; (5) estimate factor scores for each individual.

## Examples
**The toothpaste ("dentífrico") study.** 30 respondents rate agreement (1–7 scale) with 6 statements about toothpaste-purchase motivations ($V_1$ prevents cavities, $V_2$ leaves teeth shiny, $V_3$ strengthens gums, $V_4$ freshens breath, $V_5$ prevention of weakening teeth is not important [reverse-coded], $V_6$ whiteness is the most important consideration). Correlation inspection shows $V_1,V_3,V_5$ correlate strongly (health-benefit cluster) and $V_2,V_4,V_6$ correlate moderately (cosmetic-benefit cluster) — a visual preview of the two factors to come. Bartlett's test rejects $H_0$ (independence) and $KMO>0.5$, both confirming factor analysis is appropriate. Using the Principal Components method (the most commonly used method in practice, since it always gives a solution), the two resulting factor scores separate respondents cleanly: individuals who value the health benefit (negative $F_1$) score low on the cosmetic factor $F_2$ regardless, while cosmetic-oriented respondents score high on $F_2$ — and this factor-based grouping is later shown to match the groups found independently by [[Hierarchical Cluster Analysis|hierarchical cluster analysis]] on the same data, cross-validating both methods.

**Applied paper.** Campo-Arias et al. (*Revista Cubana de Salud Pública*, 2019) apply factor analysis (and internal-consistency/reliability analysis) to the Okasha Suicidality Scale in adolescents — a psychometric-scale-validation use case of exactly the kind Factor Analysis is designed for (confirming that a questionnaire's items load on the intended latent construct).

## See also
[[Factor Analysis - The Orthogonal Factor Model]], [[Bartlett's Test of Sphericity]], [[Kaiser-Meyer-Olkin (KMO) Index]], [[Factor Analysis - Estimation Methods]], [[Factor Analysis - Number of Factors]], [[Factor Rotation]], [[Principal Component Analysis]], [[Hierarchical Cluster Analysis]]
