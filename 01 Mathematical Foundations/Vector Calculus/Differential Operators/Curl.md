---
title: "Curl"
domain: "Mathematical Foundations"
course: "Vector Calculus"
course_name: "Mathematical Methods for Physics"
unit: "Differential Operators"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Unit 1 contents"
tags: [vector-calculus, differential-operators]
---
## Definition
For a $C^1$ vector field $F=(F_1,F_2,F_3)$, the **curl** (Spanish *rotacional*) is
$$\nabla\times F=\det\begin{pmatrix}e_1&e_2&e_3\\\partial_x&\partial_y&\partial_z\\F_1&F_2&F_3\end{pmatrix}=\left(\partial_yF_3-\partial_zF_2,\ \partial_zF_1-\partial_xF_3,\ \partial_xF_2-\partial_yF_1\right),$$
or $(\nabla\times F)_i=\varepsilon_{ijk}\partial_jF_k$ (see [[Cross Product]]). $F$ is **irrotational** if $\nabla\times F=0$.

## Properties
### Physical meaning: circulation per unit area
For a small disc $D_\varepsilon$ through $x$ with unit normal $n$,
$$(\nabla\times F)(x)\cdot n=\lim_{\varepsilon\to0}\frac{1}{\pi\varepsilon^2}\oint_{\partial D_\varepsilon}F\cdot ds,$$
by [[Stokes' Theorem]]. For a fluid, $\nabla\times v$ is twice the local angular velocity (vorticity). Faraday's law: $\nabla\times E=-\partial_tB$.

### Gradients are irrotational
$\nabla\times(\nabla f)=0$ for $C^2$ $f$: $(\nabla\times\nabla f)_i=\varepsilon_{ijk}\partial_j\partial_kf=0$ (antisymmetric $\varepsilon$ against symmetric mixed partials).
**Converse (Poincaré lemma):** on a simply connected domain (e.g. all of $\mathbb{R}^3$), $\nabla\times F=0$ implies $F=\nabla f$ for some $f$. Without simple connectivity it fails: $F=\left(\frac{-y}{x^2+y^2},\frac{x}{x^2+y^2},0\right)$ has zero curl on $\mathbb{R}^3$ minus the $z$-axis but circulation $2\pi$ around it.

### Identities
- $\nabla\cdot(\nabla\times F)=0$ (see [[Divergence]]).
- $\nabla\times(fF)=f\,\nabla\times F+\nabla f\times F$.
- $\nabla\times(\nabla\times F)=\nabla(\nabla\cdot F)-\nabla^2F$ (from the $\varepsilon$–$\delta$ identity; used to derive the wave equation from Maxwell's equations).

### In curvilinear coordinates
$$\nabla\times F=\frac{1}{h_1h_2h_3}\det\begin{pmatrix}h_1e_1&h_2e_2&h_3e_3\\\partial_1&\partial_2&\partial_3\\h_1F_1&h_2F_2&h_3F_3\end{pmatrix}$$
(see [[Curvilinear Coordinates]]).

### In the plane
For $F=(P,Q,0)$, $\nabla\times F=(0,0,Q_x-P_y)$: the integrand of [[Green's Theorem]].

## Examples
Rigid rotation $F=\omega\times x=(-\omega y,\omega x,0)$ with $\omega=(0,0,\omega)$: $\nabla\times F=(0,0,\omega-(-\omega))=(0,0,2\omega)$, twice the angular velocity. Its divergence is $0$: a rotation compresses nothing.

## See also
[[Divergence]], [[Gradient]], [[Stokes' Theorem]], [[Green's Theorem]], [[Line Integral]], [[Helmholtz Decomposition]], [[Cross Product]]
