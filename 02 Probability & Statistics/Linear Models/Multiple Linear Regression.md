---
title: "Multiple Linear Regression"
domain: "Probability & Statistics"
course: "Linear Models"
course_code: "MA2003B"
course_name: "Multivariate Data Analysis"
course_unit: "Módulo II, Unit 3 - Regresión Lineal Múltiple"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2003B Modulo II slides (Regresion lineal multiple); TC2004B W5D1 slides (Multiple regression analysis: self-concept and academic achievement example, N=103)"
tags: [multivariate-data-analysis, regression, dependence-analysis, data-science-analysis]
---
## Definition
**Multiple linear regression** generalizes [[Simple Linear Regression and Least Squares|simple linear regression]] to $p-1$ predictors. The theoretical (population) model is
$$
Y = \beta_0+\beta_1X_1+\beta_2X_2+\cdots+\beta_{p-1}X_{p-1}+\varepsilon
$$
and the model estimated from a sample of $n$ observations is $\hat y_i = \hat\beta_0+\hat\beta_1x_{i1}+\cdots+\hat\beta_{p-1}x_{i,p-1}$, fit in R with `lm(y ~ x1 + x2 + ...)`.

## Properties
### Least-squares estimation
As in the simple case, the **prediction error/residual** for observation $i$ is $e_i=y_i-\hat y_i$, and the **least-squares criterion** minimizes $\sum_i e_i^2$ over $\hat\beta_0,\dots,\hat\beta_{p-1}$ simultaneously — in matrix form, with design matrix $\mathbf{X}$ (a column of $1$'s plus the $p-1$ predictor columns) and response vector $\mathbf{y}$, $\hat{\boldsymbol\beta}=(\mathbf{X}'\mathbf{X})^{-1}\mathbf{X}'\mathbf{y}$ (see [[Matrix Algebra Foundations for Multivariate Analysis]] for the matrix inverse this requires).

### Conditions/assumptions
Checked primarily through the residuals: linearity, independence of errors, homoscedasticity (constant error variance across the range of fitted values), and normality of the errors — the same four conditions as simple linear regression, now checked jointly across all predictors.

### Iterative model-building workflow
A typical workflow in R: fit `A = lm(y ~ x1+x2+...)`; examine pairwise correlations among predictors; assess the fitted model's coefficients and significance; identify non-significant predictors and remove them; refit and repeat. E.g. starting from `y~x1,x2,x3,x4,x5,x6`, finding $x_4$ non-significant, refitting as `y~x1,x3,x4,x5,x6` (a typo/inconsistency in the source slide's own worked trace — the point illustrated is the *iterative remove-and-refit* process, not the exact variable list), and settling on `y~x1,x3,x5,x6`. See [[Model Selection Criteria for Regression]] for the formal criteria (rather than ad hoc significance-trimming) used to compare candidate models systematically, and [[Regression Diagnostics - Outliers and Influential Observations]] for verifying the fitted model afterward.

### Design requirements (TC2004B)
One continuous dependent variable and two or more predictors; as a rule of thumb at least 50 cases and at least 10 cases per predictor. The assumptions are stated for the population: independent observations, normal $Y$ at each combination of predictor values, equal variances there (homoscedasticity), and linearity in each predictor with the others held constant.

### Coefficient of multiple determination
$R^2=1-\dfrac{SS_{\text{res}}}{SS_{\text{tot}}}$ is the proportion of the variance of $Y$ explained by the set of predictors; $R=\sqrt{R^2}$ is the **multiple correlation**, the correlation between $Y$ and $\hat Y$ (the best linear combination of the predictors). Each $\hat\beta_j$ is a **partial** regression coefficient: the change in $\hat Y$ per unit of $X_j$ with the other predictors held fixed. $R^2$ never decreases when a predictor is added, which is why adjusted $R^2$ and the criteria in [[Model Selection Criteria for Regression]] exist.

<!-- ADDED: canonical, not in course sources -->
### Overall F test of $R^2$
With $k$ predictors and $n$ observations, $H_0:\beta_1=\cdots=\beta_k=0$ (equivalently, population $R^2=0$) is tested with
$$
F=\frac{R^2/k}{(1-R^2)/(n-k-1)}=\frac{SS_{\text{reg}}/k}{SS_{\text{res}}/(n-k-1)}\ \sim\ F_{k,\;n-k-1}\ \text{under }H_0 .
$$
The two forms agree because $SS_{\text{reg}}=R^2SS_{\text{tot}}$ and $SS_{\text{res}}=(1-R^2)SS_{\text{tot}}$; under normal errors the two sums of squares are independent scaled $\chi^2$ variables with $k$ and $n-k-1$ degrees of freedom, so their ratio follows the [[F distribution]].

### Nested-model F test (change in $R^2$)
To test whether $q$ extra predictors add to a reduced model with $k_r$ predictors (full model: $k_f=k_r+q$),
$$
F=\frac{(R^2_f-R^2_r)/q}{(1-R^2_f)/(n-k_f-1)}\ \sim\ F_{q,\;n-k_f-1}\ \text{under }H_0:\text{the extra }\beta\text{'s are }0 .
$$
For $q=1$ this $F$ equals $t^2$ for the added coefficient.

### t tests and standardized coefficients
Each coefficient is tested with $t=\hat\beta_j/\operatorname{SE}(\hat\beta_j)$ on $n-k-1$ degrees of freedom. Raw coefficients cannot be compared across predictors measured in different units; the **standardized** (beta) coefficients $\hat\beta_j^{*}=\hat\beta_j\,s_{X_j}/s_Y$ are the coefficients obtained after z-scoring every variable (see [[Data Scaling and Standardization]]) and are on a common scale. Under [[Multicollinearity]] even standardized coefficients are unstable, so comparisons need care.

## Examples
**Self-concept and academic achievement** (TC2004B, $n=103$). Academic achievement (AA) is predicted from academic self-concept (ASC) and general self-concept (GSC):
$$
\hat Y=36.83+3.52\,X_{\text{ASC}}-0.44\,X_{\text{GSC}} .
$$
- Prediction for ASC $=6$, GSC $=4$: $36.83+21.12-1.76=56.19$ (the slide reports $56.23$, presumably from unrounded coefficients).
- $R^2=0.16$ ($R=0.41$). Overall test: $F=\dfrac{0.16/2}{0.84/100}\approx9.52>F_{0.05;2,100}\approx3.09$, so the two predictors together are related to AA.
- ASC alone: $R^2_r=0.160$; both: $R^2_f=0.161$. Nested test: $F=\dfrac{0.001/1}{0.839/100}\approx0.119<F_{0.05;1,100}\approx3.94$, so GSC adds nothing once ASC is in the model. Its own $t$ test agrees ($t\approx-0.03$, not significant).
- Standardized coefficients: $\hat\beta^{*}_{\text{ASC}}=0.417$, $\hat\beta^{*}_{\text{GSC}}=-0.038$, so ASC is by far the stronger predictor.

**Shear strength experiment.** An experiment measures the impact of force, power, temperature, and time on shear strength (resistencia al corte) across 30 runs (a designed experiment with repeated center points), asking which combination of these four predictors best explains shear strength — a direct multiple-regression model-selection exercise, continued in [[Model Selection Criteria for Regression]] and [[Regression Diagnostics - Outliers and Influential Observations]] (which reuse the same "Al corte" dataset for diagnostics).

**Applied papers.** Quinde-Rosales et al. (*Dom. Cien.* 2018) apply multiple regression to model investment and financing for Ecuador's agricultural sector against macroeconomic predictors; Ferniza Garza's orthopedics thesis fits a multiple regression model relating bone mineral density to hip radiograph measurements — both are real-world instances of the same "several quantitative predictors, one continuous response" setup as the course's own shear-strength example.

## See also
[[Simple Linear Regression and Least Squares]], [[F distribution]], [[Regularization]], [[Multicollinearity]], [[Model Selection Criteria for Regression]], [[Regression Diagnostics - Outliers and Influential Observations]], [[Confidence and Prediction Intervals in Regression]], [[Matrix Algebra Foundations for Multivariate Analysis]]
