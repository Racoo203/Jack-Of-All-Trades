---
title: "Chain Rule (Multivariable)"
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
**Case 1.** If $z=f(x,y)$ is differentiable and $x=g(t)$, $y=h(t)$ are differentiable, then
$$\frac{dz}{dt}=\frac{\partial f}{\partial x}\frac{dx}{dt}+\frac{\partial f}{\partial y}\frac{dy}{dt}=\nabla f(\mathbf r(t))\cdot\mathbf r'(t).$$
**Case 2.** If $x=g(s,t)$ and $y=h(s,t)$, then $\frac{\partial z}{\partial s}=f_x\frac{\partial x}{\partial s}+f_y\frac{\partial y}{\partial s}$, and similarly for $t$.

**General form.** For differentiable $\mathbf g:\mathbb R^k\to\mathbb R^n$ and $\mathbf f:\mathbb R^n\to\mathbb R^m$, the Jacobian matrices multiply:
$$D(\mathbf f\circ\mathbf g)(\mathbf u)=D\mathbf f(\mathbf g(\mathbf u))\,D\mathbf g(\mathbf u).$$
Each entry is a sum over every path in the dependency tree from the output to the variable.

## Properties
### Proof of case 1
By differentiability of $f$ at $(x,y)=\mathbf r(t)$, $\Delta z=f_x\Delta x+f_y\Delta y+\varepsilon_1\Delta x+\varepsilon_2\Delta y$ with $\varepsilon_i\to0$ as $(\Delta x,\Delta y)\to\mathbf 0$. Divide by $\Delta t$ and let $\Delta t\to0$. Since $g,h$ are differentiable, $\Delta x,\Delta y\to0$ (so $\varepsilon_i\to0$) and $\Delta x/\Delta t\to x'(t)$, $\Delta y/\Delta t\to y'(t)$. Differentiability of $f$, not mere existence of partials, is what makes this work.

### Implicit differentiation
If $F(x,y)=0$ defines $y$ as a differentiable function of $x$ and $F_y\neq0$, differentiating $F(x,y(x))=0$ gives $F_x+F_y\,y'=0$:
$$\frac{dy}{dx}=-\frac{F_x}{F_y}.$$
Likewise if $F(x,y,z)=0$ defines $z(x,y)$ and $F_z\neq0$: $\ \dfrac{\partial z}{\partial x}=-\dfrac{F_x}{F_z}$ and $\dfrac{\partial z}{\partial y}=-\dfrac{F_y}{F_z}$. (The implicit function theorem guarantees that such a function exists when $F$ is $C^1$ and $F_y\neq0$ or $F_z\neq0$.)

### Consequences used elsewhere
- $D_{\mathbf u}f=\nabla f\cdot\mathbf u$ ([[Directional Derivative]]) is case 1 with $\mathbf r(t)=\mathbf a+t\mathbf u$.
- The gradient is orthogonal to level sets: differentiate $f(\mathbf r(t))=k$.
- Changing variables in a gradient or a PDE (polar, cylindrical, spherical) is case 2 (see [[Curvilinear Coordinates]]).
- Along a trajectory of an ODE, $\frac{d}{dt}V(\mathbf x(t))=\nabla V\cdot\mathbf x'$. This is how conserved quantities are checked in the [[Lotka-Volterra Predator-Prey Model]].

## Examples
**Case 1.** $z=x^2y+3xy^4$ with $x=\sin2t$, $y=\cos t$:
$$\frac{dz}{dt}=(2xy+3y^4)(2\cos2t)+(x^2+12xy^3)(-\sin t).$$
At $t=0$, $(x,y)=(0,1)$, so $\frac{dz}{dt}=3\cdot2+0=6$.

**Polar change.** For $z=f(x,y)$ with $x=r\cos\theta$, $y=r\sin\theta$: $z_r=f_x\cos\theta+f_y\sin\theta$ and $z_\theta=-f_xr\sin\theta+f_yr\cos\theta$. Hence $f_x^2+f_y^2=z_r^2+\frac1{r^2}z_\theta^2$, the squared length of the gradient in polar form.

**Implicit.** $x^3+y^3+z^3+6xyz=1$: $\ \dfrac{\partial z}{\partial x}=-\dfrac{3x^2+6yz}{3z^2+6xy}=-\dfrac{x^2+2yz}{z^2+2xy}$.

## See also
[[Partial Derivative]], [[Tangent Plane and Linear Approximation]], [[Directional Derivative]], [[Gradient]], [[Curvilinear Coordinates]], [[Parametric Curve]]
