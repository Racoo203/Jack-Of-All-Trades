---
title: "Non-satiation"
domain: "Finance & Markets"
course: "Utility Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 1 (Utility Theory and Investment Risk)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 1 slides (Risk); problem sheet for topic 2"
tags: [mathematics-of-portfolios, utility-theory]
---
## Definition
An investor is **non-satiated** if more wealth is always better: a [[Utility function]] $U$ is strictly increasing,
$$
U'(W)>0\quad\text{for every }W .
$$
$U'(W)$ is the **marginal utility of wealth**.

## Properties
### It says nothing about risk
Non-satiation fixes the sign of $U'$. The attitude to risk is in the sign of $U''$ ([[Risk Aversion]]). A gambler and a cautious investor both prefer more to less. In a risk-averse investor the marginal utility is positive and *decreasing*: each extra pound adds something, and less than the previous one.

### It is what first-order dominance needs
If all that is known of an investor is $U'>0$, portfolios can be compared only by [[First-order stochastic dominance]].

### It limits the quadratic utility
For $U(W)=aW-bW^2$ with $a,b>0$, $U'(W)=a-2bW>0$ only while $W<\frac a{2b}$. Above that value the investor would prefer to be poorer, so the function can be used only when all the outcomes are below $\frac a{2b}$. The logarithmic, power and exponential utilities have $U'>0$ on their whole domain.

### Consequence for portfolios
Between two portfolios with the same variance, the one with the greater expected return is chosen. It is one of the assumptions of the [[Markowitz model]], and explains why only the upper half of the minimum-variance curve is efficient ([[Efficient frontier]]).

## Examples
**From the course.** $U(x)=x+ax^2$ with absolute risk aversion $0.5$ at $x=1$: $\frac{-2a}{1+2a}=0.5$ gives $a=-\frac16$. Then $U'(x)=1-\frac x3>0$ requires $x<3$.

## See also
[[Utility function]], [[Risk Aversion]], [[Absolute Risk Aversion]], [[First-order stochastic dominance]], [[Markowitz model]]
