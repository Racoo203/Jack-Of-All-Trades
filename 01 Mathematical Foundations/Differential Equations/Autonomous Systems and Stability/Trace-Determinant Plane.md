---
title: "Trace-Determinant Plane"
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
source_ref: "MA1002B ma1002b-21 (análisis de estabilidad, MIT Linear Phase Portrait applet), Análisis cualitativo de los sistemas de ED slides, criterio-estabilidad.png; Zill & Cullen §10.2"
tags: [differential-equations, dynamical-systems, stability]
---
## Definition
For the plane linear system $x'=ax+by$, $y'=cx+dy$ ($\mathbf X'=A\mathbf X$) with $\Delta=\det A=ad-bc\neq0$ and $\tau=\operatorname{tr}A=a+d$, the characteristic polynomial is $\lambda^2-\tau\lambda+\Delta$, so
$$\lambda=\frac{\tau\pm\sqrt{\tau^2-4\Delta}}{2},\qquad\lambda_1+\lambda_2=\tau,\quad\lambda_1\lambda_2=\Delta .$$
The type of the critical point $\mathbf 0$ is determined by where $(\tau,\Delta)$ lies relative to the axes and the parabola $\tau^2=4\Delta$:

| Region | Eigenvalues | Critical point |
|---|---|---|
| $\Delta<0$ | real, opposite signs | **saddle** (unstable) |
| $\Delta>0$, $\tau^2>4\Delta$, $\tau<0$ | real, both negative | **stable node** (attractor) |
| $\Delta>0$, $\tau^2>4\Delta$, $\tau>0$ | real, both positive | **unstable node** (repeller, source) |
| $\Delta>0$, $\tau^2<4\Delta$, $\tau<0$ | complex, $\operatorname{Re}<0$ | **stable spiral** |
| $\Delta>0$, $\tau^2<4\Delta$, $\tau>0$ | complex, $\operatorname{Re}>0$ | **unstable spiral** |
| $\Delta>0$, $\tau=0$ | purely imaginary | **centre** (stable, not asymptotically) |
| $\tau^2=4\Delta$ | repeated real | **degenerate node** (or a star if $A=\lambda I$), stable iff $\tau<0$ |

## Properties
<!-- ADDED: canonical, not in course sources -->
### Why the table holds
$\Delta<0$ means $\lambda_1\lambda_2<0$: one growing and one decaying direction (saddle, the eigenvector lines are the separatrices). $\Delta>0$ means equal signs (real case) or a conjugate pair; then the sign of $\tau=2\operatorname{Re}\lambda$ decides stability. The discriminant $\tau^2-4\Delta$ separates real (nodes) from complex (spirals, rotation at frequency $\beta=\tfrac12\sqrt{4\Delta-\tau^2}$).

### Asymptotic stability in one line
$\mathbf 0$ is asymptotically stable iff $\Delta>0$ and $\tau<0$, the interior of the second quadrant of the $(\tau,\Delta)$-plane. This is the $2\times2$ case of [[Stability of Critical Points]] and of the Routh–Hurwitz conditions for $\lambda^2+a_1\lambda+a_0$ ($a_1=-\tau>0$, $a_0=\Delta>0$).

<!-- ADDED: canonical, not in course sources -->
### Geometry of nodes and spirals
In a node, trajectories approach tangent to the eigenvector of the eigenvalue closer to zero (the slow direction). In a spiral the rotation sense is read from one vector of the field, e.g. the sign of $y'$ on the positive $x$-axis ($c$).

## Examples
- $A=\begin{pmatrix}1&3\\5&3\end{pmatrix}$: $\Delta=-12$, saddle.
- $A=\begin{pmatrix}-2&1\\1&-2\end{pmatrix}$: $\tau=-4$, $\Delta=3$, $\tau^2-4\Delta=4>0$: stable node ($\lambda=-1,-3$).
- $A=\begin{pmatrix}6&-1\\5&4\end{pmatrix}$: $\tau=10$, $\Delta=29$, $\tau^2-4\Delta=-16<0$: unstable spiral ($\lambda=5\pm2i$).
- Damped oscillator $x''+2\lambda x'+\omega_0^2x=0$ as a system: $\tau=-2\lambda$, $\Delta=\omega_0^2$; under-, critically and over-damped motion are the stable spiral, degenerate node and stable node regions ([[Mass-Spring System]]).

## See also
[[Stability of Critical Points]], [[Phase Plane]], [[Eigenvalue Method for Linear Systems]], [[Linearization]], [[Determinant]], [[Routh-Hurwitz Criterion]]
