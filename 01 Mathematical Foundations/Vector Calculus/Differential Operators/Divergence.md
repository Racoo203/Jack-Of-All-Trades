---
title: "Divergence"
domain: "Mathematical Foundations"
course: "Vector Calculus"
course_name: "Mathematical Methods for Physics"
unit: "Differential Operators"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Unit 1 contents; F1009 Tarea 2 (divergence in curvilinear coordinates)"
tags: [vector-calculus, differential-operators]
---
## Definition
For a $C^1$ vector field $F=(F_1,F_2,F_3)$ on $\mathbb{R}^3$, the **divergence** is the scalar field
$$\nabla\cdot F=\frac{\partial F_1}{\partial x}+\frac{\partial F_2}{\partial y}+\frac{\partial F_3}{\partial z}.$$
$F$ is **incompressible** (solenoidal) if $\nabla\cdot F=0$.

## Properties
### Physical meaning: net outflow per unit volume
For a small ball $B_\varepsilon(x)$,
$$\nabla\cdot F(x)=\lim_{\varepsilon\to0}\frac{1}{\operatorname{vol}(B_\varepsilon)}\iint_{\partial B_\varepsilon}F\cdot dS,$$
which follows from the [[Divergence Theorem]] and continuity of $\nabla\cdot F$. Positive: source; negative: sink. For a fluid velocity field it is the rate of volume expansion; in electrostatics, Gauss's law $\nabla\cdot E=\rho/\varepsilon_0$.

### Identities
- $\nabla\cdot(fF)=f\,\nabla\cdot F+\nabla f\cdot F$.
- $\nabla\cdot(F\times G)=G\cdot(\nabla\times F)-F\cdot(\nabla\times G)$.
- $\nabla\cdot(\nabla\times F)=0$ for $C^2$ $F$: in index form $\partial_i\varepsilon_{ijk}\partial_jF_k=0$ because $\varepsilon_{ijk}$ is antisymmetric in $i,j$ while $\partial_i\partial_j$ is symmetric (mixed partials commute).
- $\nabla\cdot\nabla f=\nabla^2f=f_{xx}+f_{yy}+f_{zz}$ (Laplacian). $\nabla^2f=0$ is Laplace's equation (harmonic functions, potential theory).

### In curvilinear coordinates
With scale factors $h_1,h_2,h_3$ (see [[Curvilinear Coordinates]]):
$$\nabla\cdot F=\frac{1}{h_1h_2h_3}\left[\partial_1(h_2h_3F_1)+\partial_2(h_1h_3F_2)+\partial_3(h_1h_2F_3)\right].$$
Cylindrical: $\nabla\cdot F=\frac1r\partial_r(rF_r)+\frac1r\partial_\theta F_\theta+\partial_zF_z$. Spherical ($\theta$ azimuth, $\phi$ polar): $\nabla\cdot F=\frac{1}{r^2}\partial_r(r^2F_r)+\frac{1}{r\sin\phi}\partial_\theta F_\theta+\frac{1}{r\sin\phi}\partial_\phi(\sin\phi\,F_\phi)$.

## Examples
$F=\dfrac{x}{\lVert x\rVert^3}$ (inverse-square field, $r\neq0$). In spherical coordinates $F=r^{-2}e_r$, so $\nabla\cdot F=\frac{1}{r^2}\partial_r(r^2\cdot r^{-2})=0$ away from the origin. Yet the flux through any sphere around the origin is $\iint r^{-2}\,r^2\sin\phi\,d\phi\,d\theta=4\pi$: the [[Divergence Theorem]] does not apply because $F$ is singular at $0$. All the "divergence" sits at the origin: $\nabla\cdot F=4\pi\delta^3$ in the sense of distributions.

## See also
[[Divergence Theorem]], [[Curl]], [[Gradient]], [[Curvilinear Coordinates]], [[Helmholtz Decomposition]], [[Unit Step and Dirac Delta Functions]]
