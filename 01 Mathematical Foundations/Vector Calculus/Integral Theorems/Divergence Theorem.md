---
title: "Divergence Theorem"
domain: "Mathematical Foundations"
course: "Vector Calculus"
course_name: "Mathematical Methods for Physics"
unit: "Integral Theorems"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Formulario P1 (9); Marsden & Tromba (3e) §8.4 exercise list (T3)"
tags: [vector-calculus, integral-theorems]
---
## Definition
**Gauss's (divergence) theorem.** Let $W\subset\mathbb{R}^3$ be a bounded solid whose boundary $\partial W$ is a closed piecewise-smooth surface, oriented by the outward normal $n$. If $F$ is $C^1$ on an open set containing $W$,
$$\iint_{\partial W}F\cdot dS=\iiint_W\nabla\cdot F\,dV .$$
Net flux out of a closed surface = total source strength inside.

## Properties
### Proof for a "simple" solid
It suffices to show $\iint_{\partial W}F_3\,e_3\cdot n\,dS=\iiint_W\partial_zF_3\,dV$ (the $x,y$ parts are identical) for $W=\{(x,y)\in D,\ \varphi_1(x,y)\le z\le\varphi_2(x,y)\}$. By the fundamental theorem of calculus,
$$\iiint_W\partial_zF_3\,dV=\iint_D\big[F_3(x,y,\varphi_2)-F_3(x,y,\varphi_1)\big]\,dx\,dy .$$
On the top surface the outward normal points up, and $e_3\cdot n\,dS=dx\,dy$. On the bottom it points down, and $e_3\cdot n\,dS=-dx\,dy$. On any vertical sides $e_3\cdot n=0$. So the flux is the same double integral. General solids are cut into simple pieces, and the fluxes across the internal cuts cancel (the two pieces see opposite normals).

### Consequences
- **Meaning of divergence**: shrinking $W$ to a point gives flux per unit volume (see [[Divergence]]).
- **Gauss's law**: $\iint_{\partial W}E\cdot dS=Q_{\text{enc}}/\varepsilon_0\iff\nabla\cdot E=\rho/\varepsilon_0$.
- **Continuity equation**: conservation of mass in every volume, $\frac{d}{dt}\iiint_W\rho\,dV=-\iint_{\partial W}\rho v\cdot dS$, holds for all $W$ iff $\partial_t\rho+\nabla\cdot(\rho v)=0$.
- **Green's identities**: applying it to $F=f\nabla g$ gives $\iiint_W(f\nabla^2g+\nabla f\cdot\nabla g)\,dV=\iint_{\partial W}f\,\partial_ng\,dS$. This yields uniqueness for Laplace/Poisson problems and is used in the [[Helmholtz Decomposition]].
- **Singularities**: the hypothesis "$C^1$ on all of $W$" matters. For the inverse-square field, the divergence is $0$ wherever it is defined, yet the flux out of a sphere is $4\pi$ (see [[Divergence]]). For a region that excludes the origin, apply the theorem between two surfaces: the flux through any closed surface enclosing the origin equals $4\pi$.

## Examples
$F=(x^3,y^3,z^3)$ out of the unit sphere. $\nabla\cdot F=3(x^2+y^2+z^2)=3r^2$, so in spherical coordinates
$$\iiint_W3r^2\,dV=\int_0^{2\pi}\!\!\int_0^\pi\!\!\int_0^13r^2\cdot r^2\sin\phi\,dr\,d\phi\,d\theta=3\cdot\tfrac15\cdot2\cdot2\pi=\tfrac{12\pi}{5}.$$

## See also
[[Divergence]], [[Surface Integral]], [[Stokes' Theorem]], [[Green's Theorem]], [[Helmholtz Decomposition]], [[Curvilinear Coordinates]]
