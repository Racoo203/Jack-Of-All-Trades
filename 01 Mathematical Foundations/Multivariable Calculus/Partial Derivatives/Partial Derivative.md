---
title: "Partial Derivative"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
unit: "Partial Derivatives"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [multivariable-calculus, partial-derivatives]
---
## Definition
For $f:D\subseteq\mathbb R^2\to\mathbb R$ and an interior point $(a,b)$, the **partial derivatives** are
$$f_x(a,b)=\lim_{h\to0}\frac{f(a+h,b)-f(a,b)}{h},\qquad f_y(a,b)=\lim_{h\to0}\frac{f(a,b+h)-f(a,b)}{h},$$
when the limits exist. Notations: $f_x=\frac{\partial f}{\partial x}=\partial_xf=D_1f$. In $\mathbb R^n$, $\partial f/\partial x_i$ varies $x_i$ alone. To compute one, differentiate in that variable and treat the others as constants.

**Higher order.** $f_{xx}=(f_x)_x$, $f_{xy}=(f_x)_y=\frac{\partial^2f}{\partial y\,\partial x}$, and so on. In the subscript notation the order of differentiation is read left to right.

## Properties
### Geometric meaning
$f_x(a,b)$ is the slope, at $x=a$, of the trace curve $z=f(x,b)$ cut from the graph by the plane $y=b$: the rate of change of $f$ in the $x$-direction. More generally, a rate in an arbitrary direction is a [[Directional Derivative]]. Partial derivatives are directional derivatives along the coordinate axes.

### Existence of partials is weak
Partial derivatives only look along two lines, so they can exist at a point where $f$ is not even continuous. For $f(x,y)=\frac{xy}{x^2+y^2}$ with $f(0,0)=0$, $f$ vanishes on both axes, so $f_x(0,0)=f_y(0,0)=0$. Yet $f$ has no limit at the origin (see [[Limit and Continuity (Multivariable)]]). Continuity of the partials is what upgrades them to differentiability (see [[Tangent Plane and Linear Approximation]]).

### Mixed partials
If $f_{xy}$ and $f_{yx}$ are continuous near a point, they are equal there: [[Schwarz's Theorem]]. All second partials together form the [[Hessian Matrix]], and the first partials form the [[Gradient]].

### Partial differential equations
Equations relating a function to its partial derivatives model fields: Laplace $u_{xx}+u_{yy}=0$ ([[Laplace's Equation]]), heat $u_t=k\,u_{xx}$ ([[Heat Equation]]), wave $u_{tt}=c^2u_{xx}$ ([[Wave Equation]]).

## Examples
$f(x,y)=x^3+x^2y^3-2y^2$: $f_x=3x^2+2xy^3$ and $f_y=3x^2y^2-4y$, so $f_x(2,1)=16$ and $f_y(2,1)=8$. Second order: $f_{xx}=6x+2y^3$, $f_{yy}=6x^2y-4$, and $f_{xy}=f_{yx}=6xy^2$.

$u(x,t)=e^{-kt}\sin x$ solves the heat equation: $u_t=-ke^{-kt}\sin x$ and $u_{xx}=-e^{-kt}\sin x$, so $u_t=k\,u_{xx}$.

## See also
[[Function of Several Variables]], [[Directional Derivative]], [[Gradient]], [[Schwarz's Theorem]], [[Hessian Matrix]], [[Chain Rule (Multivariable)]], [[Tangent Plane and Linear Approximation]]
