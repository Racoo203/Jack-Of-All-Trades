---
title: "Residual Analysis"
domain: "Probability & Statistics"
course: "Linear Models"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Módulo 2 - Regresión lineal y no lineal"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 slides 2-1, 2-3, 2-4 (verificación del modelo); Activities 5–8; Devore §13.1"
tags: [statistical-analysis, regression, diagnostics]
---
## Definition
After fitting a regression model, the **residuals** $e_i=y_i-\hat y_i$ are the observable stand-ins for the unobservable errors $\varepsilon_i$. **Residual analysis** checks the model's assumptions on the errors through the residuals:

1. **Linearity**: $E[\varepsilon_i]=0$ at every $x$, i.e. the mean structure is right;
2. **Normality**: $\varepsilon_i\sim N(0,\sigma^2)$;
3. **Homoscedasticity**: constant variance $\operatorname{Var}(\varepsilon_i)=\sigma^2$;
4. **Independence** of the errors.

The tests of [[Significance Tests for Regression Coefficients]] and the intervals of [[Confidence and Prediction Intervals in Regression]] are only trustworthy if these hold.

## Properties
### Residuals sum to zero (with an intercept)
The normal equation for $\beta_0$ is $\partial S/\partial\beta_0=-2\sum(y_i-\hat\beta_0-\hat\beta_1x_i)=0$, so

$$
\sum_{i=1}^n e_i=0\quad\text{and}\quad \bar e=0
$$

for **every** least-squares fit that includes an intercept. Likewise $\sum x_{ij}e_i=0$ for each predictor and $\sum\hat y_ie_i=0$: the residuals are orthogonal to the fitted values.

Consequence: the course's "zero mean" check, `t.test(A$residuals)`, always returns $t=0$ (up to rounding) and $p=1$ when the model has an intercept. It cannot detect anything. A wrong mean structure shows up instead as a **pattern** in residuals plotted against $\hat y$ or against each $x_j$ (curvature means a missing term, see [[Regression with Transformed Variables]]).

### The checks and their tools

| Assumption | Graphical check | Formal check |
|---|---|---|
| Linearity / correct mean | residuals vs $\hat y$ and vs each $x_j$: random band around 0 | lack-of-fit test (with replicates) |
| Normality | histogram, QQ plot (`qqnorm`, `qqline`) | Shapiro–Wilk `shapiro.test` ([[Graphical and Statistical Tests for Normality]]) |
| Homoscedasticity | residuals vs $\hat y$: constant spread, no funnel | Breusch–Pagan (`lmtest::bptest`) |
| Independence | residuals vs time/order | Durbin–Watson (`lmtest::dwtest`) |

<!-- ADDED: canonical, not in source notes -->
Breusch–Pagan regresses the squared residuals on the predictors and tests whether that auxiliary regression explains anything; Durbin–Watson, $d=\sum_{i\ge2}(e_i-e_{i-1})^2/\sum e_i^2\approx2(1-\hat\rho_1)$, detects first-order autocorrelation in ordered data ($d\approx2$ means none).

### Reading a normality test correctly
$H_0$: the errors are Normal. A p-value above $\alpha$ means the data are **compatible** with normality, not that they "come from a Normal distribution" ([[P-value#What it is not]]). With small $n$ the test has little power; with very large $n$ it rejects trivial departures. Read it together with the QQ plot.

<!-- CORRECTED: MA1031 slide 2-4 concludes from a non-significant Shapiro test that "the data come from a Normal distribution"; changed to "compatible with normality" because failing to reject H0 does not establish it. -->

### Outliers and influence
Unusual points are found through standardized/studentized residuals, leverage and Cook's distance: [[Regression Diagnostics - Outliers and Influential Observations]].

### What to do when a check fails
Curvature: add terms or transform ([[Regression with Transformed Variables]]). Funnel-shaped spread: transform $Y$ (often $\log Y$), or use weighted least squares or robust standard errors. Correlated errors: time-series models. Non-normality with large $n$ matters less for the coefficient tests (CLT), but matters for prediction intervals.

## Examples
In the quadratic sales model of the course (sales vs seniority, $n=15$), residuals vs fitted values showed a random band around 0 but heteroscedasticity could not be ruled out; Shapiro–Wilk did not reject normality and the QQ plot showed mild departures in the tails plus one high outlier, left in because of the small sample.

## See also
[[Simple Linear Regression and Least Squares]], [[Multiple Linear Regression]], [[Regression Diagnostics - Outliers and Influential Observations]], [[Graphical and Statistical Tests for Normality]], [[Significance Tests for Regression Coefficients]]
