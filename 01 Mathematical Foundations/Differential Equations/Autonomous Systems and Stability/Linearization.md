---
title: "Linearization"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "MA1002B"
course_name: "Modeling Systems with Differential Equations"
course_unit: "Módulo 3 - Sistemas autónomos y estabilidad"
unit: "Autonomous Systems and Stability"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1002B ma1002b-22 Linealización y estabilidad local; Zill & Cullen §10.3"
tags: [differential-equations, dynamical-systems, stability]
---
## Definition
Near a critical point $\mathbf X_1$ of the autonomous system $\mathbf X'=\mathbf g(\mathbf X)$ ($\mathbf g(\mathbf X_1)=\mathbf 0$), replace $\mathbf g$ by its first-order Taylor polynomial:
$$\mathbf X'\approx\mathbf g'(\mathbf X_1)\,(\mathbf X-\mathbf X_1),$$
where $\mathbf g'(\mathbf X_1)$ is the **Jacobian matrix** at $\mathbf X_1$. For a plane system $x'=P(x,y)$, $y'=Q(x,y)$:
$$A=\begin{pmatrix}P_x&P_y\\Q_x&Q_y\end{pmatrix}_{(x_1,y_1)} .$$
The **linearized system** $\mathbf U'=A\mathbf U$ for the deviation $\mathbf U=\mathbf X-\mathbf X_1$ is analysed with the [[Trace-Determinant Plane]].

**Stability criterion.** If the components of $\mathbf g$ have continuous partial derivatives near $\mathbf X_1$:
- all eigenvalues of $A$ have negative real part $\Rightarrow$ $\mathbf X_1$ is asymptotically stable;
- some eigenvalue has positive real part $\Rightarrow$ $\mathbf X_1$ is unstable.

## Properties
### Why it works
Write $\mathbf g(\mathbf X)=A(\mathbf X-\mathbf X_1)+\mathbf r(\mathbf X)$ with $\lVert\mathbf r\rVert=o(\lVert\mathbf X-\mathbf X_1\rVert)$. When every eigenvalue satisfies $\operatorname{Re}\lambda<0$, the linear part contracts at an exponential rate that the small remainder cannot overcome close enough to $\mathbf X_1$; the positive-real-part case is symmetric. The stronger **Hartman–Grobman theorem** says that near a **hyperbolic** critical point (no eigenvalue with zero real part) the nonlinear phase portrait is topologically the same as the linear one: saddles stay saddles, nodes stay nodes, spirals stay spirals.
<!-- ADDED: canonical, not in source notes -->

### When linearization is inconclusive
If some eigenvalue has zero real part, i.e. $\tau=0$ with $\Delta>0$ (linear centre) or $\Delta=0$, the nonlinear terms decide: a linear centre may be a centre, a stable spiral or an unstable spiral of the full system.
<!-- CORRECTED: the slides list τ² = 4Δ among the cases with "no conclusion"; changed because on the parabola τ² = 4Δ (with Δ > 0, τ ≠ 0) the eigenvalues are real with the sign of τ, so STABILITY is still decided; only the node/spiral TYPE can change (a degenerate node may become a spiral). -->

<!-- ADDED: canonical, not in course sources -->
### Same idea elsewhere
The first-order Taylor expansion $f(x,y)\approx f(x_1,y_1)+f_x(x-x_1)+f_y(y-y_1)$ is the multivariable version of the tangent line; control engineers use the same step to linearize a nonlinear plant around an operating point before writing a [[Transfer Function]] or [[State-Space Representation]].

## Examples
**Damped pendulum** $\theta''+c\theta'+\sin\theta=0$, $x=\theta$, $y=\theta'$: $P=y$, $Q=-\sin x-cy$, Jacobian $\begin{pmatrix}0&1\\-\cos x&-c\end{pmatrix}$.
At $(0,0)$: $\tau=-c<0$, $\Delta=1>0$, asymptotically stable (spiral if $c<2$). At $(\pi,0)$: $\Delta=-1<0$, saddle, unstable.

**Logistic predator–prey** (F1010 worksheet) $R'=2R(1-R/10)-1.2RF$, $F'=-F+0.9RF$: at $(10/9,\,40/27)$ the Jacobian has $\tau=-\tfrac29$, $\Delta=\tfrac{16}{9}$, so $\lambda=-\tfrac19\pm\tfrac{\sqrt{143}}{9}i$: a stable spiral, and the populations settle to about $1.11$ prey and $1.48$ predators (in the model's units).

## See also
[[Stability of Critical Points]], [[Trace-Determinant Plane]], [[Phase Plane]], [[Lotka-Volterra Predator-Prey Model]], [[Gradient]], [[State-Space Representation]]
