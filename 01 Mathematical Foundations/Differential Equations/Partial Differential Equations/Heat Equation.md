---
title: "Heat Equation"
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
source_ref: "F1010 Ecuaciones de calor, onda, Laplace y condiciones de frontera (Canvas page), Separacion (diffusion equation); Zill & Cullen §12.2–12.3"
tags: [differential-equations, pde]
---
## Definition
The **heat (diffusion) equation** for the temperature $u(x,t)$ in a thin insulated rod is
$$\frac{\partial u}{\partial t}=k\,\frac{\partial^2u}{\partial x^2},\qquad k=\frac{K}{\gamma\rho}>0,$$
with thermal conductivity $K$, specific heat $\gamma$ and density $\rho$; $k$ is the thermal diffusivity. In space, $u_t=k\nabla^2u$.

## Properties
### Derivation
<!-- ADDED: canonical, not in source notes -->
Heat in a slice $[x,x+\Delta x]$ is $\gamma\rho A\Delta x\,u$. Fourier's law says heat flows at rate $-KAu_x$ across a cross-section. Conservation: $\gamma\rho A\Delta x\,u_t=KA\left[u_x(x+\Delta x)-u_x(x)\right]$; divide by $\Delta x$ and let it go to $0$.

### Rod with ends held at zero
Problem: $u(0,t)=u(L,t)=0$, $u(x,0)=f(x)$. With $u=X(x)T(t)$: $X''+\lambda X=0$, $T'+k\lambda T=0$. The [[Boundary Value Problem]] gives $\lambda_n=(n\pi/L)^2$, $X_n=\sin\frac{n\pi x}{L}$, and $T_n=e^{-k(n\pi/L)^2t}$. So
$$u(x,t)=\sum_{n=1}^{\infty}A_n\,e^{-k(n\pi/L)^2t}\sin\frac{n\pi x}{L},\qquad A_n=\frac2L\int_0^Lf(x)\sin\frac{n\pi x}{L}dx .$$
Higher modes decay faster ($\propto n^2$), so the profile smooths out and tends to $0$.

### Other boundary conditions
- Insulated ends $u_x(0,t)=u_x(L,t)=0$: cosine modes and a constant term; $u\to$ the average of $f$.
- Ends at fixed nonzero temperatures $T_0,T_1$: subtract the steady state $\psi(x)=T_0+(T_1-T_0)x/L$ (which solves $\psi''=0$) and solve the homogeneous problem for $u-\psi$.

<!-- ADDED: canonical, not in course sources -->
### Heat versus wave
First order in time: one initial condition, exponential decay, infinite propagation speed, smoothing. The [[Wave Equation]] is second order in time: two initial conditions, oscillation, finite speed, no smoothing. The steady state of either ($u_t=0$) satisfies [[Laplace's Equation]].

## Examples
$L=\pi$, $k=1$, $f(x)=3\sin x-\sin4x$: the data are already sine modes, so $u=3e^{-t}\sin x-e^{-16t}\sin4x$.

## See also
[[Separation of Variables (PDE)]], [[Boundary Value Problem]], [[Fourier Series]], [[Wave Equation]], [[Laplace's Equation]], [[Newton's Law of Cooling]]
