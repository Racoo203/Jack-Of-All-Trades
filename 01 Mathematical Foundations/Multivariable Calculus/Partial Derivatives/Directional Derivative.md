---
title: "Directional Derivative"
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
The **directional derivative** of $f$ at $\mathbf a$ in the direction of a **unit** vector $\mathbf u$ is
$$D_{\mathbf u}f(\mathbf a)=\lim_{h\to0}\frac{f(\mathbf a+h\mathbf u)-f(\mathbf a)}{h},$$
the rate of change of $f$ per unit distance moving from $\mathbf a$ along $\mathbf u$. For $\mathbf u=\mathbf e_i$ it is the [[Partial Derivative]] $\partial f/\partial x_i$. A direction given by a non-unit $\mathbf v$ must first be normalized, $\mathbf u=\mathbf v/\lVert\mathbf v\rVert$.

## Properties
### Formula through the gradient
If $f$ is differentiable at $\mathbf a$, then
$$D_{\mathbf u}f(\mathbf a)=\nabla f(\mathbf a)\cdot\mathbf u .$$
*Proof.* Let $g(h)=f(\mathbf a+h\mathbf u)$. Then $D_{\mathbf u}f(\mathbf a)=g'(0)$, and by the [[Chain Rule (Multivariable)]] $g'(0)=\nabla f(\mathbf a)\cdot\mathbf u$.

### Maximizing over directions
By the geometric form of the [[Dot Product]], $D_{\mathbf u}f=\lVert\nabla f\rVert\cos\theta$, where $\theta$ is the angle between $\nabla f$ and $\mathbf u$. Hence, when $\nabla f(\mathbf a)\neq\mathbf 0$:
- the largest rate is $\lVert\nabla f\rVert$, in the direction of $\nabla f$ (steepest ascent);
- the smallest is $-\lVert\nabla f\rVert$, along $-\nabla f$ (the descent direction of gradient methods);
- the rate is $0$ along directions orthogonal to $\nabla f$, which are tangent to the level set.

The [[Gradient]] note derives the geometry of these facts.

### All directional derivatives do not give differentiability
For $f(x,y)=\frac{x^2y}{x^4+y^2}$ with $f(0,0)=0$ and $\mathbf u=\langle a,b\rangle$: if $b\neq0$, $\frac{f(ha,hb)}{h}=\frac{a^2b}{h^2a^4+b^2}\to\frac{a^2}{b}$, and if $b=0$ the derivative is $0$. Every directional derivative exists, yet $f$ is not continuous at the origin (it equals $\tfrac12$ along $y=x^2$; see [[Limit and Continuity (Multivariable)]]). The formula $\nabla f\cdot\mathbf u$ would give $0$ in every direction, which is false here, so it really needs differentiability.

## Examples
$f(x,y)=x^2y^3-4y$ at $(2,-1)$ in the direction of $\mathbf v=\langle2,5\rangle$: $\nabla f=\langle2xy^3,\,3x^2y^2-4\rangle=\langle-4,8\rangle$ and $\mathbf u=\langle2,5\rangle/\sqrt{29}$, so
$$D_{\mathbf u}f(2,-1)=\frac{-8+40}{\sqrt{29}}=\frac{32}{\sqrt{29}}\approx5.94 .$$
The maximum rate at that point is $\lVert\langle-4,8\rangle\rVert=4\sqrt5\approx8.94$, toward $\langle-1,2\rangle$.

## See also
[[Gradient]], [[Partial Derivative]], [[Chain Rule (Multivariable)]], [[Dot Product]], [[Tangent Plane and Linear Approximation]], [[Line Search]]
