---
title: "Generalised Pareto Distribution"
domain: "Probability & Statistics"
course: "Extreme Value Theory"
course_code: "MA216"
course_name: "Survival Analysis"
course_unit: "Chapter 9 - Extreme Value Theory"
level: MSc
status: drafted
confidence: 0
tags: [survival-analysis, extreme-value-theory, gpd]
---
## Definition
The **Generalised Pareto Distribution (GPD)** is the limiting law of threshold exceedances in [[Extreme Value Theory]]. For $X$ with cdf $F$ and a high threshold $u$, define the **excess** $X-u\mid X>u$, with conditional cdf
$$
F_u(x) = P(X-u\leq x\mid X>u) = \frac{P(u<X\leq x+u)}{P(X>u)} = \frac{F(x+u)-F(u)}{1-F(u)}
$$
**Threshold exceedance theorem.** As $u$ increases toward the right endpoint of $F$, $F_u(x)\to G(x)$, the **Generalised Pareto Distribution (GPD)** with shape $\gamma$ and scale $\beta$:
$$
G(x) = \begin{cases}1-\left(1+\gamma\dfrac{x}{\beta}\right)^{-1/\gamma} & \gamma\neq 0\\ 1-\exp\left(-\dfrac{x}{\beta}\right) & \gamma=0\end{cases}
$$

## Properties
### Worked derivation: Exponential exceedances are exponential (memoryless property)
For $F(x)=1-e^{-\lambda x}$:
$$
F_u(x) = \frac{\left(1-e^{-\lambda(x+u)}\right)-\left(1-e^{-\lambda u}\right)}{1-(1-e^{-\lambda u})} = \frac{e^{-\lambda u}-e^{-\lambda(x+u)}}{e^{-\lambda u}} = 1-e^{-\lambda x}
$$
identical to the original exponential — the GPD limit is exact (not merely asymptotic) here, which is exactly the memoryless property of the exponential distribution.

### GPD scaling laws
If $X-u_0\mid X>u_0$ follows $\mathrm{GPD}(\gamma,\beta)$, then for any higher threshold $u>u_0$, $X-u\mid X>u$ follows $\mathrm{GPD}(\gamma^*,\beta^*)$ with
$$
\gamma^*=\gamma, \qquad \beta^*=\beta+\gamma(u-u_0)
$$
so once the GPD is fitted at the threshold where the asymptotic approximation starts to hold, fits at any higher threshold follow by this scaling rule rather than by refitting.

## See also
[[Extreme Value Theory]], [[Generalised Extreme Value Distribution]], [[Exponential distribution]], [[Pareto distribution]], [[Value at Risk]], [[Tail Value at Risk]]
