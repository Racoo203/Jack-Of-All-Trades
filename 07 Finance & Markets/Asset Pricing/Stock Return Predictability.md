---
title: "Stock Return Predictability"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 3 - Predictive Analytics"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lectures 2-3 readings and R scripts; Welch and Goyal (2008); Campbell and Thompson (2008); Gu, Kelly and Xiu (2020), Empirical asset pricing via machine learning"
tags: [big-data-in-finance, asset-pricing, prediction, forecasting]
---
## Definition
**Return predictability** is the question of whether variables known at time $t$ forecast the excess return $r_{t+1}$ better than its historical mean. The linear predictive regression is
$$r_{t+1}=\alpha+\boldsymbol\beta^\top\mathbf x_t+\varepsilon_{t+1},$$
with predictors such as the dividend yield, interest rate spreads, past returns or measures of attention.

## Properties
### Out-of-sample $R^2$
The benchmark is the mean of past returns, $\bar r_t$. Over a test period
$$R^2_{OS}=1-\frac{\sum_t(r_{t+1}-\hat r_{t+1})^2}{\sum_t(r_{t+1}-\bar r_t)^2}.$$
It is positive only if the model beats the mean and can easily be negative. Welch and Goyal show that many predictors of the equity premium with good in-sample fit fail this test.

### Small values can matter
<!-- ADDED: canonical, not in source notes -->
A mean-variance investor with risk aversion $\gamma$ holds $w=\hat\mu/(\gamma\sigma^2)$ in the risky asset. Without a predictor the average excess return of the portfolio is $\mu^2/(\gamma\sigma^2)=S^2/\gamma$, with $S$ the [[Sharpe ratio]]. Now let the predictor explain a fraction $R^2$ of the variance. The conditional mean then has variance $R^2\sigma^2$ and the residual variance is $(1-R^2)\sigma^2$, which gives
$$\frac{1}{\gamma}\cdot\frac{S^2+R^2}{1-R^2}.$$
The proportional gain is $\dfrac{R^2(1+S^2)}{(1-R^2)S^2}\approx R^2/S^2$. Hence $R^2$ must be compared with $S^2$, not with 1. With a monthly Sharpe ratio of $0.1$, $S^2=0.01$ and a monthly $R^2$ of $0.5\%$ raises the average return by about half, before costs.

### Methods in the course
- The lasso ([[Regularization]]) to select among many predictors.
- ARMA models ([[ARMA Process]]) for the return itself.
- Neural networks ([[Neural Networks]], [[Long Short-Term Memory]]) and support vector machines, which allow non-linear effects. Gu, Kelly and Xiu find that trees and neural networks improve on linear models, mainly through interactions between predictors.

### Relation to efficiency
Predictability does not refute the [[Efficient Market Hypothesis]] by itself, because expected returns may vary with risk. A predictable return that remains after costs and risk adjustment would.

### Pitfalls
- Random train-test splits: use past data to predict the future ([[Time Series Cross-Validation]]).
- $R^2$ computed as the squared correlation between forecast and outcome, as in the lecture's lasso script. It ignores bias and scale and is never negative, so it can hide a useless model.
- Many predictors tried and only the best reported.

## Examples
FTSE 100 daily returns, recursive forecasts for the last 1,000 days of the class data: an AR(1) has $R^2_{OS}=0.18\%$ against the recursive mean. The [[Diebold-Mariano Test]] gives $0.50$, so this is not distinguishable from zero.

## See also
[[Efficient Market Hypothesis]], [[Alpha signal]], [[Diebold-Mariano Test]], [[Factor model]], [[Information Demand]], [[Regularization]], [[Asset Pricing Anomalies]]
