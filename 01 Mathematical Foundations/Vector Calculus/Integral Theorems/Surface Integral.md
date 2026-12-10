---
title: "Surface Integral"
domain: "Mathematical Foundations"
course: "Vector Calculus"
course_name: "Mathematical Methods for Physics"
unit: "Integral Theorems"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Formulario P1 (4)"
tags: [vector-calculus, integration]
---
## Definition
A parametrized surface is $\Phi:D\subset\mathbb{R}^2\to\mathbb{R}^3$, $(u,v)\mapsto\Phi(u,v)$, with tangent vectors $T_u=\partial_u\Phi$, $T_v=\partial_v\Phi$. It is **regular** where $T_u\times T_v\neq0$; then $n=\frac{T_u\times T_v}{\lVert T_u\times T_v\rVert}$ is a unit normal.

- **Scalar surface integral** (area, mass): $\displaystyle\iint_Sf\,dS=\iint_Df(\Phi(u,v))\,\lVert T_u\times T_v\rVert\,du\,dv$. With $f=1$ it gives the area.
- **Flux** of a vector field: $\displaystyle\iint_SF\cdot dS=\iint_DF(\Phi(u,v))\cdot(T_u\times T_v)\,du\,dv=\iint_SF\cdot n\,dS$.

## Properties
### Why $\lVert T_u\times T_v\rVert$
A small rectangle $[u,u+\Delta u]\times[v,v+\Delta v]$ maps approximately to the parallelogram spanned by $T_u\Delta u$ and $T_v\Delta v$, whose area is $\lVert T_u\times T_v\rVert\Delta u\Delta v$ (see [[Cross Product]]). Summing and taking limits gives the formula, just as the Jacobian determinant does for volumes ([[Curvilinear Coordinates]]).

### Orientation
The flux depends on the choice of normal: reversing it changes the sign. Closed surfaces are oriented by the outward normal (as in the [[Divergence Theorem]]). Non-orientable surfaces (Möbius strip) have no consistent flux.

### Graphs
For $z=g(x,y)$: $\Phi=(x,y,g)$, $T_x\times T_y=(-g_x,-g_y,1)$, so $dS=\sqrt{1+g_x^2+g_y^2}\,dx\,dy$.

### Standard parametrizations
Sphere of radius $R$ (course convention: $\theta$ azimuth, $\phi$ polar): $\Phi=(R\cos\theta\sin\phi,R\sin\theta\sin\phi,R\cos\phi)$, $\lVert T_\phi\times T_\theta\rVert=R^2\sin\phi$, outward normal $e_r$. Cylinder $x^2+y^2=R^2$: $\Phi=(R\cos\theta,R\sin\theta,z)$, $\lVert T_\theta\times T_z\rVert=R$.

## Examples
Flux of $F=(x,y,z)$ out of the sphere $\lVert x\rVert=R$: on the sphere $F\cdot n=R$, so the flux is $R\cdot4\pi R^2=4\pi R^3$. Check with the [[Divergence Theorem]]: $\nabla\cdot F=3$ and $\iiint3\,dV=3\cdot\tfrac43\pi R^3=4\pi R^3$ ✓.

## See also
[[Divergence Theorem]], [[Stokes' Theorem]], [[Line Integral]], [[Cross Product]], [[Curvilinear Coordinates]]
