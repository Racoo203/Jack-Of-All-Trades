---
title: "Extreme Value Theory"
domain: Probability & Statistics
course: "Extreme Value Theory"
course_code: "MA216"
course_name: "Survival Analysis"
course_unit: "Chapter 9 - Extreme Value Theory"
level: MSc
status: drafted
confidence: 0
tags: [survival-analysis, extreme-value-theory, gev, gpd]
---
## Definition
Insurers traditionally fit a single loss distribution to an *entire* dataset of past claims, including extremes. Because the bulk of the data is non-extreme, this majority dominates the fit, so the tail is underweighted and the resulting model can **underestimate** the likelihood and severity of rare, catastrophic events (underpricing, inadequate reserving). **Extreme value theory (EVT)** instead fits a distribution specifically to the *tail*, in one of two ways:

- **Block maxima**: split the data into blocks (e.g. one per year) and take the maximum claim in each block, $X_M=\max\{X_1,\dots,X_n\}$. These converge to a [[Generalised Extreme Value Distribution|Generalised Extreme Value (GEV)]] distribution.
- **Threshold exceedances**: fix a high threshold $u$ and look at all values exceeding it. These converge to a [[Generalised Pareto Distribution]] (GPD).

In both cases, convergence to a fixed limiting family holds regardless of the underlying distribution of individual claims — in the same way the CLT gives a universal limit for (normalised) sums, EVT gives a universal limit for (normalised) maxima/exceedances.

## Properties
### Relevance to actuarial applications
EVT is used to model extreme claim sizes, catastrophic mortality shocks, and the tails of loss distributions for reinsurance pricing and reserving — related in spirit to [[Tail Dependence]], though EVT concerns the marginal tail of a single variable while tail dependence concerns the *joint* tail behaviour of two variables via a [[Copula|copula]].

How heavy the underlying tail is determines which limit applies; see [[Maximum Domain of Attraction]] and [[Tail Weight of Distributions]].

## See also
[[Generalised Extreme Value Distribution]], [[Generalised Pareto Distribution]], [[Maximum Domain of Attraction]], [[Tail Weight of Distributions]], [[Parametric Survival Models]], [[Tail Dependence]], [[Weibull distribution]], [[Gamma distribution]], [[Pareto distribution]]
