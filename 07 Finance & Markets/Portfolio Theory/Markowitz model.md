---
title: "Markowitz model"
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
tags: [mathematics-of-portfolios, portfolio-theory, optimization]
---
## Definition
The **Markowitz** or **mean-variance** model chooses the portfolio that, for a given expected return $\mu_P$, has the smallest variance:
$$
\min_w\ \tfrac12w^TVw\quad\text{subject to}\quad w^T\mu=\mu_P,\quad w^T\mathbf 1=1,\quad(\text{and }w\ge0\text{ if there are no short sales}).
$$
**Assumptions.** One period; investors who prefer more to less and are risk averse; who look only at mean and variance; $\mu$ and $V$ known; no taxes or transaction costs; assets infinitely divisible.

## Properties
### Solution with short sales
Suppose $V$ is positive definite and the $\mu_i$ are not all equal. Let
$$
\alpha=\mathbf 1^TV^{-1}\mathbf 1,\quad\beta=\mathbf 1^TV^{-1}\mu,\quad\gamma=\mu^TV^{-1}\mu,\quad\delta=\alpha\gamma-\beta^2>0 .
$$
Then
$$
w=V^{-1}(\lambda\mu+\eta\mathbf 1),\qquad\lambda=\frac{\alpha\mu_P-\beta}\delta,\quad\eta=\frac{\gamma-\beta\mu_P}\delta .
$$
*Proof.* The Lagrangian is $\frac12w^TVw-\lambda(w^T\mu-\mu_P)-\eta(w^T\mathbf 1-1)$ ([[Lagrange Multipliers]]). Setting its gradient to zero, $Vw=\lambda\mu+\eta\mathbf 1$. Substituting in the constraints,
$$
\gamma\lambda+\beta\eta=\mu_P,\qquad\beta\lambda+\alpha\eta=1,
$$
whose solution is the one given. $\delta>0$ by the Cauchy-Schwarz inequality with the product $x^TV^{-1}y$. The objective is convex and the constraints linear, so the stationary point is the global minimum. $\blacksquare$

The weights are linear in $\mu_P$. From this come the [[Efficient frontier]] and the [[Two-fund separation theorem]].

### Without short sales
With $w\ge0$ there is no formula. The [[Karush–Kuhn–Tucker conditions]] add a multiplier $u_i\ge0$ per asset, with $u_iw_i=0$, and it is solved as a quadratic program (Solver, in the labs). The frontier is worse or equal, and the weights piecewise linear.

### Equivalent forms
Maximising $w^T\mu$ for a given variance, or $w^T\mu-\frac A2w^TVw$ with $A>0$ the risk aversion, gives the same efficient portfolios. In the last, $A$ plays the role of $\mu_P$ ([[Multi-Objective Optimization]]).

### When mean and variance are enough
If $U$ is quadratic ([[Absolute Risk Aversion]]), or if the returns are jointly normal or elliptical. Otherwise it is an approximation, good for small risks.

### Its practical weakness
<!-- ADDED: canonical, not in source notes -->
The solution uses $V^{-1}$, so it amplifies the errors of the estimates: it puts a lot of weight on what was overestimated. The usual remedies are constraints on the weights, shrinking $\mu$ and $V$ towards something simple, a factor model, or ignoring $\mu$ (minimum variance, risk parity).

## Examples
**Three shares** (course). $\mu=(14,8,20)$, $\sigma=(6,3,15)$, $\rho_{12}=0.5$, $\rho_{13}=0.2$, $\rho_{23}=0.4$.

| $\mu_P$ | $w$ | $\sigma_P$ |
|---|---|---|
| 10 | (0.275, 0.696, 0.029) | 3.43 |
| 12 | (0.490, 0.422, 0.088) | 4.31 |
| 14 | (0.706, 0.147, 0.147) | 5.42 |

```python
import numpy as np
mu = np.array([14., 8, 20]); s = np.array([6, 3, 15])
V = np.array([[1,.5,.2],[.5,1,.4],[.2,.4,1]]) * np.outer(s, s)
Vi = np.linalg.inv(V); one = np.ones(3)
a, b, g = one@Vi@one, one@Vi@mu, mu@Vi@mu; d = a*g - b*b
for m in (10, 12, 14):
    w = Vi @ ((a*m - b)/d*mu + (g - b*m)/d*one)
    print(m, w.round(3), round((w@V@w)**.5, 2))
# 10 [0.275 0.696 0.029] 3.43
# 12 [0.49  0.422 0.088] 4.31
# 14 [0.706 0.147 0.147] 5.42
```

## See also
[[Efficient frontier]], [[Minimum variance portfolio]], [[Optimal risky portfolio]], [[Portfolio variance]], [[Lagrange Multipliers]], [[Karush–Kuhn–Tucker conditions]], [[Single-index model]], [[CAPM]]
