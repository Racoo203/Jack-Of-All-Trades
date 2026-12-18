---
title: "Laplace's Equation"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "6. Ecuaciones diferenciales parciales"
unit: "Partial Differential Equations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1010 Separacion (list of classical PDEs), Ecuaciones de calor, onda, Laplace (Canvas page); Zill & Cullen §12.5, §13.1"
tags: [differential-equations, pde]
---
## Definition
**Laplace's equation** is
$$\nabla^2u=0,\qquad\text{in the plane: }u_{xx}+u_{yy}=0 .$$
Its $C^2$ solutions are **harmonic functions**. It describes steady-state temperature, electrostatic potential in charge-free regions, and potential flow. With a source term, $\nabla^2u=F$ is **Poisson's equation**.

## Properties
### Dirichlet problem on a rectangle
$0<x<a$, $0<y<b$, $u=0$ on three sides and $u(x,b)=f(x)$. Separating $u=X(x)Y(y)$: $X''+\lambda X=0$ with $X(0)=X(a)=0$ gives $X_n=\sin\frac{n\pi x}{a}$; then $Y''-\lambda_nY=0$ with $Y(0)=0$ gives $Y_n=\sinh\frac{n\pi y}{a}$. Hence
$$u=\sum_{n\ge1}A_n\sinh\frac{n\pi y}{a}\sin\frac{n\pi x}{a},\qquad A_n=\frac{2}{a\,\sinh(n\pi b/a)}\int_0^af(x)\sin\frac{n\pi x}{a}dx .$$
If several sides carry data, solve one problem per side and add (superposition).

### Disc (polar coordinates)
$u_{rr}+\frac1ru_r+\frac{1}{r^2}u_{\theta\theta}=0$. With $u=R(r)\Theta(\theta)$: $\Theta''+n^2\Theta=0$ (periodicity forces integer $n$) and $r^2R''+rR'-n^2R=0$, a [[Cauchy-Euler Equation]] with $R=r^{\pm n}$ (and $1,\ln r$ for $n=0$). Boundedness at the centre keeps $r^n$:
$$u(r,\theta)=\frac{a_0}{2}+\sum_{n\ge1}r^n(a_n\cos n\theta+b_n\sin n\theta),$$
with $a_n,b_n$ from the [[Fourier Series]] of the boundary data scaled by the radius.

### Mean value and maximum principle
<!-- ADDED: canonical, not in source notes -->
The value of a harmonic function at a point equals its average over any circle centred there (from the disc solution at $r=0$: $u(0)=a_0/2$). Consequently a non-constant harmonic function has no interior maximum or minimum, which gives uniqueness for the Dirichlet problem.

### Link to complex analysis
<!-- ADDED: canonical, not in source notes -->
The real and imaginary parts of a [[Holomorphic Function]] are harmonic (Cauchy–Riemann equations give $u_{xx}=v_{yx}=-u_{yy}$), and [[Conformal Mapping]] carries harmonic functions to harmonic functions.

## Examples
$u=x^2-y^2$ and $u=e^x\sin y$ are harmonic. On the unit disc with boundary data $\cos2\theta$, the solution is $u=r^2\cos2\theta=x^2-y^2$.

## See also
[[Separation of Variables (PDE)]], [[Heat Equation]], [[Wave Equation]], [[Cauchy-Euler Equation]], [[Fourier Series]], [[Holomorphic Function]], [[Divergence]]
