---
title: "Stability of Critical Points"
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
source_ref: "MA1002B ma1002b-21 (estabilidad para SEDL), ma1002b-22 Linealización y estabilidad local, Estabilidad de SEDL page; Zill & Cullen §10.2–10.3"
tags: [differential-equations, dynamical-systems, stability]
---
## Definition
Let $\mathbf X_1$ be a critical point of the autonomous system $\mathbf X'=\mathbf g(\mathbf X)$, and let $\mathbf X(t)$ be the solution with $\mathbf X(0)=\mathbf X_0\neq\mathbf X_1$.
- $\mathbf X_1$ is **(locally) stable** if for every $\rho>0$ there is $r>0$ such that $\lVert\mathbf X_0-\mathbf X_1\rVert<r$ implies $\lVert\mathbf X(t)-\mathbf X_1\rVert<\rho$ for all $t>0$: starting close enough keeps you within any prescribed distance.
- $\mathbf X_1$ is **asymptotically stable** if it is stable and, in addition, $\lim_{t\to\infty}\mathbf X(t)=\mathbf X_1$ whenever $\lVert\mathbf X_0-\mathbf X_1\rVert<r$.
- $\mathbf X_1$ is **unstable** if it is not stable: there is $\rho>0$ such that for every $r>0$ some $\mathbf X_0$ with $\lVert\mathbf X_0-\mathbf X_1\rVert<r$ has $\lVert\mathbf X(t)-\mathbf X_1\rVert\ge\rho$ for some $t>0$.

## Properties
### Linear systems: the eigenvalue criterion
For $\mathbf X'=A\mathbf X$ with $\det A\neq0$ (so $\mathbf 0$ is the only critical point), every solution is a combination of terms $t^je^{\lambda t}$ ([[Eigenvalue Method for Linear Systems]]). Hence:
1. $\lim_{t\to\infty}\mathbf X(t)=\mathbf 0$ for every $\mathbf X_0$ iff every eigenvalue has negative real part (asymptotically stable). For $n=2$: $\Delta=\det A>0$ and $\tau=\operatorname{tr}A<0$.
2. If some eigenvalue has positive real part, there are $\mathbf X_0$ arbitrarily close to $\mathbf 0$ with $\mathbf X(t)$ unbounded (unstable).
3. For $n=2$ with purely imaginary eigenvalues ($\Delta>0$, $\tau=0$) every solution is periodic: $\mathbf 0$ is a **centre**, stable but not asymptotically stable.
<!-- CORRECTED: the slides state "X(t) is periodic iff the eigenvalues have zero real part" for general n; changed to the n = 2 statement because for n ≥ 3 a deficient (repeated) imaginary eigenvalue produces t·cos/t·sin terms, which are unbounded, not periodic. -->

<!-- ADDED: canonical, not in course sources -->
### Why "dominant exponential" decides
As $t\to\infty$ the term $t^je^{\lambda t}$ with the largest $\operatorname{Re}\lambda$ dominates; polynomial factors $t^j$ cannot beat a negative exponential, and cannot rescue a positive one.

### Nonlinear systems
Near a critical point, stability follows from the Jacobian $\mathbf g'(\mathbf X_1)$ when no eigenvalue has zero real part; see [[Linearization]]. When the test is inconclusive, Lyapunov functions or a conserved quantity are needed (as for the [[Lotka-Volterra Predator-Prey Model]]).

### Relation to control
<!-- ADDED: canonical, not in source notes -->
Asymptotic stability of $\mathbf 0$ for $\mathbf X'=A\mathbf X$ is the state-space version of "all poles in the open left half-plane" ([[BIBO Stability and Pole Location]]); the [[Routh-Hurwitz Criterion]] checks it from the characteristic polynomial without computing roots.

## Examples
$x'=-x+y$, $y'=-2y$: $\lambda=-1,-2$, asymptotically stable (stable node). $x'=y$, $y'=-x$: $\lambda=\pm i$, a centre (stable, not asymptotically). $x'=x$, $y'=-y$: $\lambda=1,-1$, a saddle (unstable).

## See also
[[Phase Plane]], [[Trace-Determinant Plane]], [[Linearization]], [[Eigenvalue Method for Linear Systems]], [[BIBO Stability and Pole Location]], [[Routh-Hurwitz Criterion]]
