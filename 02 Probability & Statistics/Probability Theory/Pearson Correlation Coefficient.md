---
title: "Pearson Correlation Coefficient"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Módulo 1 - Prolegómenos y correlación"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 slides 1-3 Coeficiente de correlación lineal de Pearson, 1-4 PH-Coeficiente de correlación; Devore §12.5"
tags: [statistical-analysis, correlation, hypothesis-testing]
---
## Definition
For random variables $X,Y$ with means $\mu_X,\mu_Y$ and standard deviations $\sigma_X,\sigma_Y>0$, the **covariance** is

$$
\operatorname{Cov}(X,Y)=\sigma_{XY}=E\big[(X-\mu_X)(Y-\mu_Y)\big]=E[XY]-\mu_X\mu_Y ,
$$

and the **Pearson (linear) correlation coefficient** is the covariance of the standardized variables,

$$
\rho=\frac{\sigma_{XY}}{\sigma_X\sigma_Y}=E\!\left[\frac{X-\mu_X}{\sigma_X}\cdot\frac{Y-\mu_Y}{\sigma_Y}\right].
$$

From paired data $(x_i,y_i)$, $i=1,\dots,n$, the estimates are the sample covariance $s_{xy}=\frac{1}{n-1}\sum(x_i-\bar x)(y_i-\bar y)$ and

$$
\hat\rho=r=\frac{\sum_{i=1}^n(x_i-\bar x)(y_i-\bar y)}{(n-1)\,s_x s_y}=\frac{\sum(x_i-\bar x)(y_i-\bar y)}{\sqrt{\sum(x_i-\bar x)^2\sum(y_i-\bar y)^2}} .
$$

In R: `cor(x, y)` (default `method = "pearson"`).

## Properties
### Sign of the covariance
Each product $(x_i-\bar x)(y_i-\bar y)$ is positive for points in the first and third quadrants around $(\bar x,\bar y)$ and negative in the second and fourth. If large $X$ goes with large $Y$, most points fall in quadrants I and III and the covariance is positive; with the opposite tendency it is negative; with no linear pattern the products cancel and it is near 0. Its size depends on the units, which is why it is hard to interpret; $\operatorname{Cov}(X,X)=\operatorname{Var}(X)$.

### $-1\le\rho\le1$, with equality iff the relation is exactly linear
Let $U=(X-\mu_X)/\sigma_X$ and $V=(Y-\mu_Y)/\sigma_Y$, so $\operatorname{Var}(U)=\operatorname{Var}(V)=1$ and $\operatorname{Cov}(U,V)=\rho$. Then

$$
0\le\operatorname{Var}(U\pm V)=1+1\pm2\rho=2(1\pm\rho),
$$

so $\rho\ge-1$ and $\rho\le1$. Equality $\rho=\pm1$ forces $\operatorname{Var}(U\mp V)=0$, i.e. $V=\pm U$ almost surely: $Y$ is an exact increasing (or decreasing) linear function of $X$. The same argument with sample moments gives $-1\le r\le1$ (it is Cauchy–Schwarz in $\mathbb{R}^n$). $\square$

### Unit invariance
For $a,c>0$, $\operatorname{corr}(aX+b,\,cY+d)=\operatorname{corr}(X,Y)$: the covariance scales by $ac$ and the standard deviations by $a$ and $c$. Changing metres to centimetres does not change $\rho$. (If $ac<0$ the sign flips.)

### What correlation does not say
- It measures **linear** association only: $Y=X^2$ with $X$ symmetric about 0 has $\rho=0$ but perfect dependence. Independence implies $\rho=0$, not conversely (except for jointly Normal variables).
- **Correlation is not causation.** If $A$ causes $B$ there will be correlation, but correlation between $A$ and $B$ can come from a common cause or from chance.
- $r$ is sensitive to outliers; always look at the scatter plot.

### Interpreting the size of $\lvert r\rvert$
The course's rule of thumb (an extension of Cohen's benchmarks 0.1 / 0.3 / 0.5):

| $\lvert r\rvert$ | 0–0.10 | 0.10–0.30 | 0.30–0.50 | 0.50–0.80 | 0.80–1 |
|---|---|---|---|---|---|
| correlation | null | weak | moderate | strong | very strong |

Relation to regression: in simple linear regression $\hat\beta_1=r\,s_y/s_x$ and $R^2=r^2$ (see [[Simple Linear Regression and Least Squares]]).

### Test of $H_0:\rho=0$
Assume $(X,Y)$ bivariate Normal (the course's "X and Y must be Normal"). To test $H_0:\rho=0$ against $H_1:\rho\ne0$ (or one-sided):

$$
t^*=\frac{r\sqrt{n-2}}{\sqrt{1-r^2}}\ \overset{H_0}{\sim}\ t_{n-2}.
$$

*Why.* It is exactly the t-statistic for the slope in the regression of $Y$ on $X$ ([[Significance Tests for Regression Coefficients]]). With $S_{xx}=\sum(x_i-\bar x)^2$, $S_{yy}$, $S_{xy}$ defined likewise: $\hat\beta_1=S_{xy}/S_{xx}$, $\text{SSE}=S_{yy}(1-r^2)$, $s_e^2=\text{SSE}/(n-2)$ and $\operatorname{SE}(\hat\beta_1)=s_e/\sqrt{S_{xx}}$, so

$$
\frac{\hat\beta_1}{\operatorname{SE}(\hat\beta_1)}=\frac{S_{xy}}{S_{xx}}\cdot\frac{\sqrt{S_{xx}}\sqrt{n-2}}{\sqrt{S_{yy}(1-r^2)}}=\frac{S_{xy}}{\sqrt{S_{xx}S_{yy}}}\cdot\frac{\sqrt{n-2}}{\sqrt{1-r^2}}=\frac{r\sqrt{n-2}}{\sqrt{1-r^2}} .
$$

Two degrees of freedom are lost to estimating the intercept and slope (equivalently $\mu_X$ and $\mu_Y$). Decision: reject if $\lvert t^*\rvert>t_{1-\alpha/2,\,n-2}$, or if the [[P-value]] is below $\alpha$. In R: `cor.test(x, y, alternative = "two.sided", method = "pearson", conf.level = 0.95)`.

<!-- ADDED: canonical, not in source notes -->
### Confidence interval for $\rho$ (Fisher's z)
The interval `cor.test` prints comes from $z=\operatorname{artanh}(r)=\tfrac12\ln\frac{1+r}{1-r}$, which is approximately $N\big(\operatorname{artanh}\rho,\ 1/(n-3)\big)$. Build $z\pm z_{1-\alpha/2}/\sqrt{n-3}$ and map back with $\tanh$. The interval is asymmetric around $r$ because of the bound at $\pm1$.

## Examples
**Fathers' and sons' heights** (10 pairs, heights assumed Normal), $\alpha=0.04$, $H_0:\rho=0$ vs $H_1:\rho\ne0$. `cor.test` gives $r=0.9053$, $t^*=0.9053\sqrt8/\sqrt{1-0.9053^2}=6.027$ with 8 df, p-value $=0.00031$. Critical values $\pm$`qt(0.98, 8)` $=\pm2.449$. Since $6.027>2.449$ (and $0.00031<0.04$), reject $H_0$: there is a strong, significant positive correlation. The 96% Fisher interval is $[0.620,\ 0.979]$. (The class slide's written conclusion quotes 0.640–0.978, which is the 95% interval.)

## See also
[[Simple Linear Regression and Least Squares]], [[Student's t distribution]], [[Classical Hypothesis Testing]], [[Data Matrix, Mean Vector, and Covariance Matrix]], [[Multicollinearity]], [[Stochastic Independence]], [[Expected Value]]
