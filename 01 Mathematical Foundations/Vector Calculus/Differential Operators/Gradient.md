---
title: "Gradient"
domain: "Mathematical Foundations"
course: "Vector Calculus"
course_name: "Mathematical Methods for Physics"
unit: "Differential Operators"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Formulario P1 (1)–(2); F1009 Tarea 1"
tags: [vector-calculus, differential-operators]
---
## Definition
For a differentiable scalar field $f:\mathbb{R}^n\to\mathbb{R}$, the **gradient** is the vector field
$$\nabla f=\left(\frac{\partial f}{\partial x_1},\dots,\frac{\partial f}{\partial x_n}\right).$$
The **directional derivative** in the direction of a unit vector $u$ is
$$D_uf(x)=\lim_{h\to0}\frac{f(x+hu)-f(x)}{h}=\nabla f(x)\cdot u .$$

## Properties
### Steepest ascent
$D_uf=\lVert\nabla f\rVert\cos\theta$, where $\theta$ is the angle between $u$ and $\nabla f$. So $\nabla f$ points in the direction of fastest increase, $\lVert\nabla f\rVert$ is that rate, and $-\nabla f$ is the direction of steepest descent (the basis of [[Steepest Descent]]).

### Normal to level sets
If $c(t)$ lies on the level set $f=k$, then $f(c(t))=k$, so $\frac{d}{dt}f(c(t))=\nabla f\cdot c'(t)=0$ by the chain rule. Hence $\nabla f$ is orthogonal to every tangent vector of the level surface: tangent plane at $x_0$ is $\nabla f(x_0)\cdot(x-x_0)=0$. This is the geometry behind [[Lagrange Multipliers]].

### $f$ decreases along flow lines of $-\nabla f$
If $c'(t)=-\nabla f(c(t))$, then $\frac{d}{dt}f(c(t))=\nabla f\cdot c'=-\lVert\nabla f(c(t))\rVert^2\le0$ (homework 1). In physics, a conservative force $F=-\nabla V$ pushes particles toward lower potential energy.

### Rules
Linear; $\nabla(fg)=f\nabla g+g\nabla f$; $\nabla(h\circ f)=h'(f)\nabla f$. $\nabla\times\nabla f=0$ for $C^2$ $f$ (see [[Curl]]), and $\nabla\cdot\nabla f=\nabla^2f$ is the **Laplacian**.

### Gradient fields are exactly the path-independent fields
$\int_c\nabla f\cdot ds=f(c(b))-f(c(a))$ (fundamental theorem for [[Line Integral|line integrals]]).

### In other coordinates
Cylindrical: $\nabla f=f_r\,e_r+\frac1r f_\theta\,e_\theta+f_z\,e_z$. Spherical (course convention: $\theta$ azimuth, $\phi$ polar): $\nabla f=f_r\,e_r+\frac{1}{r\sin\phi}f_\theta\,e_\theta+\frac1r f_\phi\,e_\phi$. Derivation in [[Curvilinear Coordinates]].

## Examples
$f(x,y,z)=x^2+y^2+z^2$: $\nabla f=(2x,2y,2z)=2r\,e_r$, normal to the spheres $f=k$. At $(1,1,0)$ in the direction $u=(0,0,1)$: $D_uf=0$ (moving tangentially to the sphere); in the direction $u=\tfrac1{\sqrt2}(1,1,0)$: $D_uf=\tfrac{4}{\sqrt2}=2\sqrt2=\lVert\nabla f\rVert$, the maximum.

## See also
[[Divergence]], [[Curl]], [[Line Integral]], [[Curvilinear Coordinates]], [[Steepest Descent]], [[Lagrange Multipliers]], [[Hessian Matrix]]
