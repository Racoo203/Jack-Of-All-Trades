---
title: "Single-index model"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 4 (The Single Index Model)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 4 slides (Index model); Elton, Gruber, Brown & Goetzmann, Modern Portfolio Theory and Investment Analysis"
tags: [mathematics-of-portfolios, asset-pricing, factor-models]
---
## Definition
The **single-index model** (Sharpe) assumes that the returns move together only because of one index, usually the market:
$$
R_i=\alpha_i+\beta_iR_m+\varepsilon_i,
$$
with $E[\varepsilon_i]=0$, $\operatorname{Var}(\varepsilon_i)=\sigma_{\varepsilon i}^2$ and:
1. $\operatorname{Cov}(\varepsilon_i,R_m)=0$ (by construction, in the regression);
2. $\operatorname{Cov}(\varepsilon_i,\varepsilon_j)=0$ for $i\ne j$ (this is the assumption with content).

## Properties
### Means, variances and covariances
$$
\mu_i=\alpha_i+\beta_i\mu_m,\qquad\sigma_i^2=\beta_i^2\sigma_m^2+\sigma_{\varepsilon i}^2,\qquad\sigma_{ij}=\beta_i\beta_j\sigma_m^2\ (i\ne j).
$$
*Proof of the last.* $\operatorname{Cov}(\beta_iR_m+\varepsilon_i,\ \beta_jR_m+\varepsilon_j)$ has four terms. Three are zero by (1) and (2), and $\beta_i\beta_j\operatorname{Var}(R_m)$ remains. $\blacksquare$

### Fewer parameters
$\alpha_i,\beta_i,\sigma_{\varepsilon i}^2$ for each asset, plus $\mu_m$ and $\sigma_m^2$: $3N+2$, against the $\frac{N(N+3)}2$ of the [[Markowitz model]]. For 350 shares, $1052$ against $61{,}775$.

### Portfolios
$\alpha_P=\sum w_i\alpha_i$, $\beta_P=\sum w_i\beta_i$ and
$$
\sigma_P^2=\beta_P^2\sigma_m^2+\sum_iw_i^2\sigma_{\varepsilon i}^2 .
$$
With equal weights, the second part is $\frac1N\overline{\sigma_\varepsilon^2}\to0$. What remains is $\beta_P\sigma_m$: beta measures the contribution of an asset to the risk of a large portfolio ([[Diversification]]).

### Estimation
By least squares of $R_i$ on $R_m$ ([[Simple Linear Regression and Least Squares]]): $\hat\beta_i=\frac{\widehat{\operatorname{Cov}}(R_i,R_m)}{\widehat{\operatorname{Var}}(R_m)}$ and $\hat\alpha_i=\bar R_i-\hat\beta_i\bar R_m$. The $R^2$ is the fraction of the variance due to the market. For how to correct the betas, see [[Beta (CAPM)]].

### Against the CAPM
This is a statistical description of the covariances, and any $\alpha_i$ is admissible. The [[CAPM]] is an equilibrium theory, and requires $\alpha_i=(1-\beta_i)R_F$.

### Weakness
Shares of the same sector move together beyond the market, so (2) fails and the risk of a concentrated portfolio is underestimated. Adding indices gives a [[Factor model]].

## Examples
**Estimating** (course). Share: 10, 3, 15, 9, 3. Market: 4, 2, 8, 6, 0. Means 8 and 4, $\sigma_m^2=8$, covariance 12. Then $\beta=1.5$, $\alpha=2$, residuals $2,-2,1,-2,1$, $\sigma_\varepsilon^2=2.8$, and $\sigma^2=2.25(8)+2.8=20.8$.

**Portfolio** (course). Four assets with weights ¼, $\alpha=(2,3,1,4)$, $\beta=(1.5,1.3,0.8,0.9)$, $\sigma_\varepsilon=(3,1,2,4)$, $\mu_m=8$, $\sigma_m=5$:
$$
\alpha_P=2.5,\ \beta_P=1.125,\quad\mu_P=11.5,\quad\sigma_P^2=1.125^2(25)+\tfrac{30}{16}=33.52 .
$$

## See also
[[Beta (CAPM)]], [[Factor model]], [[CAPM]], [[Portfolio variance]], [[Simple Linear Regression and Least Squares]], [[Markowitz model]], [[Beta Estimation]]
