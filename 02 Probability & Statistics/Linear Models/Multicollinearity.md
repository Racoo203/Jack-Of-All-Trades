---
title: "Multicollinearity"
domain: "Probability & Statistics"
course: "Linear Models"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Módulo 2 - Regresión lineal y no lineal"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 slide 2-3 Regresión múltiple (condiciones: no colinealidad); Activity 6"
tags: [statistical-analysis, regression, diagnostics]
---
## Definition
In a [[Multiple Linear Regression]] model, **multicollinearity** (collinearity) is strong linear dependence among the predictors $x_1,\dots,x_p$. **Perfect** collinearity, one column of the design matrix $\mathbf X$ an exact linear combination of others, makes $\mathbf X^\top\mathbf X$ singular, so the least-squares coefficients are not unique ([[Invertible Matrix Theorem]]). **Near** collinearity makes $\mathbf X^\top\mathbf X$ nearly singular: the coefficients exist but are unstable.

For predictor $j$, let $R_j^2$ be the $R^2$ of regressing $x_j$ on all the other predictors. The **variance inflation factor** is

$$
\text{VIF}_j=\frac{1}{1-R_j^2}.
$$

## Properties
### How collinearity inflates the variance
<!-- ADDED: canonical, not in source notes -->
With $S_{jj}=\sum_i(x_{ij}-\bar x_j)^2$, the sampling variance of a slope in multiple regression is

$$
\operatorname{Var}(\hat\beta_j)=\frac{\sigma^2}{S_{jj}\,(1-R_j^2)}=\frac{\sigma^2}{S_{jj}}\,\text{VIF}_j .
$$

The factor $\sigma^2/S_{jj}$ is the variance $x_j$'s slope would have on its own, so VIF is exactly how much the overlap with the other predictors inflates it; $\sqrt{\text{VIF}_j}$ inflates the standard error and shrinks the t-statistic. (Derivation: by the Frisch–Waugh–Lovell theorem, $\hat\beta_j$ equals the slope of $y$ on the part of $x_j$ not explained by the other predictors, whose sum of squares is $S_{jj}(1-R_j^2)$.)

### Symptoms
- Large standard errors and non-significant individual t-tests even though the overall F-test is highly significant ([[Significance Tests for Regression Coefficients#t-tests vs the F-test]]).
- Coefficients that change a lot, even flip sign, when a predictor or a few observations are added or removed.
- Coefficients with signs contrary to the subject matter.

Predictions inside the range of the data are **not** harmed: collinearity blurs how the effect is split between predictors, not the fitted surface.

### Detection
- **Correlation matrix** of the predictors (`cor(X)`) and pairwise scatter plots: the course's main tool. High $\lvert r\rvert$ between two predictors signals collinearity ([[Pearson Correlation Coefficient]]).
- The course also suggests regressing each predictor on the rest and looking for a high correlation, which is the VIF idea. Pairwise correlations can miss dependence involving three or more variables; VIF does not.
- Rule of thumb: VIF above 5 (or 10) is a concern. In R: `car::vif(model)`.

### Remedies
Drop one of the redundant predictors (the course's "economy of variables": the best model explains the most variability with the fewest predictors); combine them into an index; centre $x$ before forming $x^2$ in polynomial models ([[Regression with Transformed Variables]]); use principal components or ridge regression ([[Regularization]]).

## Examples
Shear strength regressed on force, power, temperature and time (the course's designed experiment): in a designed experiment the factor levels are chosen to be uncorrelated, so VIFs are near 1 and each coefficient is estimated cleanly. In observational air-quality data (the team project), pollutants such as different particle fractions are strongly correlated; including both typically gives a significant model with individually non-significant terms, and keeping one of them is the usual fix.

## See also
[[Multiple Linear Regression]], [[Significance Tests for Regression Coefficients]], [[Pearson Correlation Coefficient]], [[Model Selection Criteria for Regression]], [[Regularization]]
