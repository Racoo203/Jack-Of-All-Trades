---
title: "Efficient frontier"
domain: "Finance & Markets"
course: "Portfolio Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 2 (Mean Variance Analysis)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 2 slides (Mean variance); problem sheet 3"
tags: [mathematics-of-portfolios, portfolio-theory]
---
## Definition
A portfolio is **efficient** if no other one has at least the same expected return and at most the same risk, with one of the two strictly better. The **efficient frontier** is the set of efficient portfolios in the plane $(\sigma,\mu)$.

It is the upper part of the **minimum variance frontier**, which gives the least variance for each $\mu$. The lower part, below the [[Minimum variance portfolio]], is not efficient: for the same risk there is more return above.

## Properties
### It is a hyperbola
With only risky assets and short sales, and the constants $\alpha,\beta,\gamma,\delta$ of the [[Markowitz model]],
$$
\sigma_P^2=\frac{\alpha\mu_P^2-2\beta\mu_P+\gamma}\delta=\frac\alpha\delta\Big(\mu_P-\frac\beta\alpha\Big)^2+\frac1\alpha .
$$
*Proof.* $w=V^{-1}(\lambda\mu+\eta\mathbf 1)$, so $\sigma_P^2=w^TVw=\lambda w^T\mu+\eta w^T\mathbf 1=\lambda\mu_P+\eta$. Substitute $\lambda$ and $\eta$, and complete the square using $\gamma-\frac{\beta^2}\alpha=\frac\delta\alpha$. $\blacksquare$

In the plane $(\sigma,\mu)$ it is a hyperbola with vertex $\big(\frac1{\sqrt\alpha},\frac\beta\alpha\big)$, the minimum variance portfolio. The efficient ones are those with $\mu_P\ge\frac\beta\alpha$. In the plane $(\sigma^2,\mu)$ it is a parabola.

### The efficient set is concave
The combination of two efficient portfolios is as good as or better than the straight segment that joins them, since $\sigma_P\le w\sigma_1+(1-w)\sigma_2$ ([[Diversification]]). So the frontier has no dents.

### With a risk-free asset it is a line
It becomes the tangent from $(0,R_F)$, the line of greatest [[Sharpe ratio]] ([[Optimal risky portfolio]]). It is above the hyperbola except at the point of tangency.

### Any two generate it
The weights are linear in $\mu_P$, so every portfolio of the frontier is a combination of two of them ([[Two-fund separation theorem]]).

### Adding an asset
Never makes it worse, because the new weight can be 0. Adding constraints never improves it.

### What it does not say
Which point to choose. That depends on risk aversion: the portfolio is where an indifference curve of the investor touches the frontier.

## Examples
**From the course.** With the three shares of the [[Markowitz model]], $\alpha=0.11640$, $\beta=0.86773$, $\gamma=8.5291$, $\delta=0.23986$:
$$
\sigma_P^2=0.4853\,(\mu_P-7.4545)^2+8.5909 .
$$
At $\mu_P=12$, $\sigma_P^2=18.62$. The point $\mu_P=2.909$ has the same variance and is not efficient.

**By inspection.** $A$ (8, 10), $B$ (9, 12), $C$ (9, 11), $D$ (12, 15), as $(\mu,\sigma)$. $B$ is not efficient because of $C$. $A$, $C$ and $D$ are, among these four and without mixing them.

## See also
[[Markowitz model]], [[Minimum variance portfolio]], [[Optimal risky portfolio]], [[Two-fund separation theorem]], [[Capital market line]], [[Multi-Objective Optimization]]
