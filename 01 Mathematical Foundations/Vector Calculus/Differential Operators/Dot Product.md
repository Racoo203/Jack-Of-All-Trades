---
title: "Dot Product"
domain: "Mathematical Foundations"
course: "Vector Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
course_unit: "Semana 1 - Ecuaciones paramétricas y coordenadas polares"
unit: "Differential Operators"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1029 Semana 1, Actividad 4 (DotProduct, CrossProduct in Mathematica)"
tags: [vector-calculus, vector-algebra]
---
## Definition
For $\mathbf u=\langle u_1,\dots,u_n\rangle$ and $\mathbf v=\langle v_1,\dots,v_n\rangle$ in $\mathbb R^n$, the **dot product** (scalar product) is the number
$$\mathbf u\cdot\mathbf v=\sum_{i=1}^n u_iv_i .$$
It is the standard inner product of $\mathbb R^n$ (see [[Inner Product Space]]), and $\lVert\mathbf u\rVert=\sqrt{\mathbf u\cdot\mathbf u}$.

## Properties
### Algebraic rules
Commutative ($\mathbf u\cdot\mathbf v=\mathbf v\cdot\mathbf u$), bilinear ($(a\mathbf u+b\mathbf w)\cdot\mathbf v=a\,\mathbf u\cdot\mathbf v+b\,\mathbf w\cdot\mathbf v$), and positive definite ($\mathbf u\cdot\mathbf u\ge0$, with equality only for $\mathbf u=\mathbf 0$). All follow from the componentwise definition.

### Geometric form
If $\theta\in[0,\pi]$ is the angle between non-zero $\mathbf u,\mathbf v$, then
$$\mathbf u\cdot\mathbf v=\lVert\mathbf u\rVert\,\lVert\mathbf v\rVert\cos\theta .$$
<!-- ADDED: canonical, not in course sources -->
*Proof.* The triangle with sides $\mathbf u$, $\mathbf v$, $\mathbf u-\mathbf v$ gives, by the law of cosines, $\lVert\mathbf u-\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+\lVert\mathbf v\rVert^2-2\lVert\mathbf u\rVert\lVert\mathbf v\rVert\cos\theta$. Expanding the left side by bilinearity gives $\lVert\mathbf u\rVert^2+\lVert\mathbf v\rVert^2-2\,\mathbf u\cdot\mathbf v$; compare.

Consequences: $\mathbf u\perp\mathbf v\iff\mathbf u\cdot\mathbf v=0$; the angle is acute iff the product is positive; and $\lvert\mathbf u\cdot\mathbf v\rvert\le\lVert\mathbf u\rVert\lVert\mathbf v\rVert$ (Cauchy–Schwarz), with equality iff the vectors are parallel.

<!-- ADDED: canonical, not in course sources -->
### Projections
The **scalar projection** of $\mathbf u$ onto $\mathbf v$ is $\operatorname{comp}_{\mathbf v}\mathbf u=\frac{\mathbf u\cdot\mathbf v}{\lVert\mathbf v\rVert}$ and the **vector projection** is
$$\operatorname{proj}_{\mathbf v}\mathbf u=\frac{\mathbf u\cdot\mathbf v}{\lVert\mathbf v\rVert^2}\,\mathbf v ,$$
the unique multiple of $\mathbf v$ with $\mathbf u-\operatorname{proj}_{\mathbf v}\mathbf u\perp\mathbf v$ (general version: [[Orthogonal Projection]]).

<!-- ADDED: canonical, not in course sources -->
### Direction cosines and work
The direction angles $\alpha,\beta,\gamma$ of $\mathbf u\in\mathbb R^3$ with the axes satisfy $\cos\alpha=u_1/\lVert\mathbf u\rVert$ (and so on) and $\cos^2\alpha+\cos^2\beta+\cos^2\gamma=1$. A constant force $\mathbf F$ moving an object along the displacement $\mathbf D$ does work $W=\mathbf F\cdot\mathbf D$. For a variable force this becomes a [[Line Integral]].

### Components in other coordinates
The formula $\sum u_iv_i$ needs Cartesian components. For two points given in cylindrical coordinates $(r_1,\theta_1,z_1)$ and $(r_2,\theta_2,z_2)$, converting first gives
$$x_1x_2+y_1y_2+z_1z_2=r_1r_2\cos(\theta_1-\theta_2)+z_1z_2 .$$

## Examples
With $\mathbf a=\langle1,2,5\rangle$ and $\mathbf b=\langle2,3,-7\rangle$ (the course's Mathematica example): $\mathbf a\cdot\mathbf b=2+6-35=-27$. Then $\lVert\mathbf a\rVert=\sqrt{30}$ and $\lVert\mathbf b\rVert=\sqrt{62}$, so $\cos\theta=-27/\sqrt{1860}\approx-0.626$ and $\theta\approx128.8^\circ$ (obtuse). Their [[Cross Product]] is $\langle-29,17,-1\rangle$, and one checks it is orthogonal to both: $-29+34-5=0$ and $-58+51+7=0$.

`DotProduct[{1/3, 1/2, 7}, {1/2, 1/5, 1}, "Cylindrical"]` reads the vectors as cylindrical points, so the result is $\tfrac16\cos(0.3)+7\approx7.159$, not $\tfrac16+\tfrac1{10}+7$.

## See also
[[Cross Product]], [[Inner Product Space]], [[Orthogonal Projection]], [[Lines and Planes in Space]], [[Directional Derivative]], [[Gradient]]
