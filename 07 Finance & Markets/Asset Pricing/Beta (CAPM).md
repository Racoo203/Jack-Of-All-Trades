---
title: "Beta (CAPM)"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 4 (The Single Index Model)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 3 and 4 slides (CAPM; Index model); Elton, Gruber, Brown & Goetzmann, Modern Portfolio Theory and Investment Analysis"
tags: [mathematics-of-portfolios, asset-pricing, capm]
---
## Definition
The **beta** of an asset measures how its return moves with the market:
$$
\beta_i=\frac{\operatorname{Cov}(R_i,R_M)}{\sigma_M^2}=\rho_{iM}\,\frac{\sigma_i}{\sigma_M}.
$$
It is the slope of the regression of $R_i$ on $R_M$.

> [!warning] Course deck
> One slide writes $\sigma_i^2$ in the denominator. It is the variance of the **market**.

## Properties
### Values
| $\beta$ | Meaning |
|---|---|
| $>1$ | aggressive: amplifies the market |
| $1$ | like the market (the market itself has beta 1) |
| between 0 and 1 | defensive |
| $0$ | no market risk (the risk-free asset, or an uncorrelated one) |
| $<0$ | moves against the market, works as insurance |

### It is linear
$\beta_P=\sum_iw_i\beta_i$, because the covariance is linear. Hence $\sum_iw_{i}^M\beta_i=1$ with the market weights.

### It measures the marginal contribution to risk
$\frac{\partial\sigma_M}{\partial w_i}=\frac{\operatorname{Cov}(R_i,R_M)}{\sigma_M}=\beta_i\sigma_M$ ([[Portfolio variance]]). An asset can be very volatile and have a low beta, if its movements are specific.

### Total risk is not beta
$\sigma_i^2=\beta_i^2\sigma_M^2+\sigma_{\varepsilon i}^2$. In the [[CAPM]] only the first part is rewarded.

### Betas return to 1
An extreme estimated beta is, in part, estimation error. Two adjustments of the course:
- **Blume**: regress the betas of one period on those of the previous one and use that line to forecast, for example $\beta_{2}=0.343+0.677\,\beta_1$.
- **Vasicek**: weighted average with the mean $\bar\beta$ of all, giving less weight to the estimates with more error:
$$
\beta_i'=\frac{\sigma_{\beta_i}^2}{\sigma_{\bar\beta}^2+\sigma_{\beta_i}^2}\,\bar\beta+\frac{\sigma_{\bar\beta}^2}{\sigma_{\bar\beta}^2+\sigma_{\beta_i}^2}\,\beta_i ,
$$
where $\sigma_{\bar\beta}^2$ is the variance of the betas between shares and $\sigma_{\beta_i}^2$ the squared standard error of $\hat\beta_i$. It is the posterior mean with a normal prior ([[Conjugate prior]]).

### Leverage
<!-- ADDED: canonical, not in source notes -->
Debt raises the beta of the shares. With riskless debt and without taxes, $\beta_{\text{equity}}=\beta_{\text{assets}}\big(1+\frac DE\big)$.

## Examples
**Definition.** $\rho=0.6$, $\sigma_i=30\%$, $\sigma_M=15\%$: $\beta=1.2$. The specific part has deviation $30\sqrt{1-0.36}=24\%$.

**Blume** (course). Betas 1.5, 1.3, 0.8, 0.9 become 1.36, 1.22, 0.88, 0.95: all closer to 1.

## See also
[[CAPM]], [[Security market line]], [[Single-index model]], [[Diversification]], [[Zero-Beta CAPM]], [[Simple Linear Regression and Least Squares]], [[Beta Estimation]]
