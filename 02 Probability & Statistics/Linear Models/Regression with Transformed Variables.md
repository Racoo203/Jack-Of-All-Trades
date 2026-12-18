---
title: "Regression with Transformed Variables"
domain: "Probability & Statistics"
course: "Linear Models"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Módulo 2 - Regresión lineal y no lineal"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 slide 2-4 Regresión no lineal; Devore §13.2–13.3"
tags: [statistical-analysis, regression, model-building]
---
## Definition
A relationship that is curved in the original variables can often be fitted with ordinary least squares by **transforming** the variables so that the model is **linear in the parameters**. With data on $Y$ and $x_1,\dots,x_k$, define new predictors $z_j=g_j(x_1,\dots,x_k)$ and fit

$$
Y=\beta_0+\beta_1z_1+\beta_2z_2+\cdots+\beta_kz_k+\varepsilon .
$$

The course calls this "non-linear regression"; more precisely these are **intrinsically linear** models (non-linear in $x$, linear in $\beta$). Truly non-linear models such as $Y=\beta_0e^{\beta_1x}+\varepsilon$ need iterative non-linear least squares (`nls` in R).

Common choices:

| Model | Transformation | Fitted linear model |
|---|---|---|
| quadratic $Y=\beta_0+\beta_1x+\beta_2x^2$ | $z_1=x$, $z_2=x^2$ | `lm(y ~ x + I(x^2))` |
| logarithmic in $x$ | $z=\log x$ | `lm(y ~ log(x))` |
| reciprocal | $z=1/x$ | `lm(y ~ I(1/x))` |
| exponential growth $Y=\alpha e^{\beta x}\epsilon$ | $Y'=\log Y$ | `lm(log(y) ~ x)` |
| power $Y=\alpha x^{\beta}\epsilon$ | $Y'=\log Y$, $z=\log x$ | `lm(log(y) ~ log(x))` |

## Properties
### Everything from multiple regression carries over
Once the $z_j$ are computed, the model **is** a [[Multiple Linear Regression]] in the $z$'s, so it is estimated, tested and validated the same way: significance of each $\hat\beta_j$ ([[Significance Tests for Regression Coefficients]]), $R^2$, and the residual checks ([[Residual Analysis]]). The course's list of conditions for these models is the multiple-regression list plus **additivity**: the transformed terms must enter as a sum, so the model stays linear in $\beta$.

### Transforming $Y$ changes the error structure
$\log Y=\beta_0+\beta_1x+\varepsilon$ means $Y=e^{\beta_0}e^{\beta_1x}e^{\varepsilon}$: the error is **multiplicative**, so the spread of $Y$ grows with its level. This is why $\log Y$ is a standard fix for funnel-shaped residuals. Interpretation: a unit increase in $x$ multiplies $Y$ by $e^{\beta_1}$ (about $100\beta_1\%$ for small $\beta_1$). In the log–log model $\beta_1$ is an elasticity: % change in $Y$ per 1% change in $x$.

<!-- ADDED: canonical, not in source notes -->
### Back-transformation bias
Predicting $Y$ by $e^{\hat\beta_0+\hat\beta_1x}$ estimates the **median** of $Y$, not its mean: if $\varepsilon\sim N(0,\sigma^2)$ then $E[Y\mid x]=e^{\beta_0+\beta_1x}\,e^{\sigma^2/2}$ (the [[Lognormal distribution]] mean). Also, $R^2$ values of models with different responses ($Y$ vs $\log Y$) are not comparable, since they measure explained variance on different scales.

### Polynomial models
- Choose the degree from the residual pattern (a U-shape in residuals of the linear fit calls for $x^2$) and keep the lowest degree whose top term is significant. Keep lower-order terms when a higher one is in the model.
- $x$ and $x^2$ are strongly correlated when $x>0$; centring ($z_1=x-\bar x$, $z_2=(x-\bar x)^2$) reduces this [[Multicollinearity]] without changing the fitted curve.
- Never extrapolate a polynomial: outside the data its shape is driven by the highest-order term.

## Examples
**Sales vs seniority** (course example, $n=15$ salespeople): the linear fit $\hat y=119.70+2.353x$ had high $R^2$ and a significant slope, but the residuals curved. The quadratic $\hat y=38.04+7.302x-0.0434x^2$ had both terms significant, a higher $R^2$, residuals centred around 0 and a non-rejected Shapiro–Wilk test. The fitted parabola peaks at $x=7.302/(2\times0.0434)\approx84$ months, so beyond the observed range it would predict falling sales with seniority: a reason to read the quadratic as a description of diminishing returns inside the data, not as a law.

## See also
[[Multiple Linear Regression]], [[Residual Analysis]], [[Data Transformations for Normality (Box-Cox and Yeo-Johnson)]], [[Multicollinearity]], [[Lognormal distribution]], [[Orthogonal Polynomials]]
