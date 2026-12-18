---
title: "Significance Tests for Regression Coefficients"
domain: "Probability & Statistics"
course: "Linear Models"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Módulo 2 - Regresión lineal y no lineal"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 slides 2-1 Regresión lineal, 2-3 Regresión múltiple, 2-4 Regresión no lineal; Devore §12.3, §13.4"
tags: [statistical-analysis, regression, hypothesis-testing]
---
## Definition
In the linear model with $p$ predictors

$$
Y_i=\beta_0+\beta_1x_{i1}+\cdots+\beta_px_{ip}+\varepsilon_i,\qquad \varepsilon_i\overset{\text{iid}}{\sim}N(0,\sigma^2),
$$

fitted by least squares ([[Simple Linear Regression and Least Squares]], [[Multiple Linear Regression]]), the **t-test for a single coefficient** tests $H_0:\beta_j=0$ ("$x_j$ has no effect on $Y$, given the other predictors") against $H_1:\beta_j\ne0$ with

$$
t_j=\frac{\hat\beta_j}{\operatorname{SE}(\hat\beta_j)}\ \overset{H_0}{\sim}\ t_{n-p-1},
$$

and the **overall F-test** tests $H_0:\beta_1=\cdots=\beta_p=0$ ("the model explains nothing") with

$$
F=\frac{\text{SSR}/p}{\text{SSE}/(n-p-1)}=\frac{R^2/p}{(1-R^2)/(n-p-1)}\ \overset{H_0}{\sim}\ F_{p,\,n-p-1},
$$

where $\text{SSE}=\sum e_i^2$, $\text{SST}=\sum(y_i-\bar y)^2$, $\text{SSR}=\text{SST}-\text{SSE}$. In MA1031 "is $\hat\beta_1$ significant?" is the first validity check of every model; R reports both tests in `summary(lm(...))`.

## Properties
### Distribution of the estimators
In matrix form $\mathbf y=\mathbf X\boldsymbol\beta+\boldsymbol\varepsilon$ with $\hat{\boldsymbol\beta}=(\mathbf X^\top\mathbf X)^{-1}\mathbf X^\top\mathbf y$. Since $\hat{\boldsymbol\beta}$ is a linear function of the Normal vector $\mathbf y$,

$$
\hat{\boldsymbol\beta}\sim N\big(\boldsymbol\beta,\ \sigma^2(\mathbf X^\top\mathbf X)^{-1}\big).
$$

(Mean: $E[\hat{\boldsymbol\beta}]=(\mathbf X^\top\mathbf X)^{-1}\mathbf X^\top\mathbf X\boldsymbol\beta=\boldsymbol\beta$. Covariance: $A\,\sigma^2I\,A^\top$ with $A=(\mathbf X^\top\mathbf X)^{-1}\mathbf X^\top$ gives $\sigma^2(\mathbf X^\top\mathbf X)^{-1}$.) The error variance is estimated by $s^2=\text{SSE}/(n-p-1)$, with $(n-p-1)s^2/\sigma^2\sim\chi^2_{n-p-1}$ independent of $\hat{\boldsymbol\beta}$. Then $\operatorname{SE}(\hat\beta_j)=s\sqrt{c_{jj}}$, with $c_{jj}$ the $j$-th diagonal entry of $(\mathbf X^\top\mathbf X)^{-1}$, and $t_j$ is a standard Normal over an independent $\sqrt{\chi^2/\text{df}}$, i.e. $t_{n-p-1}$ ([[Student's t distribution]]). One df is lost per estimated coefficient, $p+1$ in total.

### Simple regression formulas
With one predictor ($p=1$), $S_{xx}=\sum(x_i-\bar x)^2$:

$$
\operatorname{SE}(\hat\beta_1)=\frac{s}{\sqrt{S_{xx}}},\qquad \operatorname{SE}(\hat\beta_0)=s\sqrt{\frac1n+\frac{\bar x^2}{S_{xx}}},\qquad \text{df}=n-2 .
$$

The slope test is algebraically the same as the test of $H_0:\rho=0$ in [[Pearson Correlation Coefficient]], and $F=t_1^2$ ([[F distribution#Link with t]]).

### t-tests vs the F-test
The F-test asks whether the predictors are useful **jointly**; each t-test asks whether one predictor adds anything **given all the others**. They can disagree: with [[Multicollinearity]] the F-test can be highly significant while no individual $t_j$ is, because correlated predictors share the same explanatory variance. Running many t-tests also inflates the chance of a spurious "significant" coefficient.

### $R^2$ and adjusted $R^2$
$R^2=\text{SSR}/\text{SST}$ never decreases when a predictor is added, so it cannot judge "economy of variables". The adjusted version penalises parameters:

$$
R^2_{\text{adj}}=1-\frac{\text{SSE}/(n-p-1)}{\text{SST}/(n-1)} .
$$

For a formal comparison of candidate models see [[Model Selection Criteria for Regression]].

### Confidence intervals
$\hat\beta_j\pm t_{1-\alpha/2,\,n-p-1}\operatorname{SE}(\hat\beta_j)$; the test rejects $H_0:\beta_j=0$ at level $\alpha$ exactly when 0 is outside this interval ([[Confidence and Prediction Intervals in Regression]]).

## Examples
Data $x=1,\dots,6$, $y=3.1, 4.9, 7.2, 8.8, 11.1, 12.9$. Least squares gives $\hat y=1.08+1.977x$, $\text{SSE}=0.1109$, $s=0.1665$, $S_{xx}=17.5$, $\operatorname{SE}(\hat\beta_1)=0.1665/\sqrt{17.5}=0.0398$, so $t_1=49.7$ with 4 df against $t_{0.975,4}=2.776$: the slope is highly significant ($p\approx10^{-6}$). $R^2=0.998$ and $F=2468=t_1^2$.

## See also
[[Simple Linear Regression and Least Squares]], [[Multiple Linear Regression]], [[Residual Analysis]], [[Multicollinearity]], [[Confidence and Prediction Intervals in Regression]], [[Student's t distribution]], [[F distribution]]
