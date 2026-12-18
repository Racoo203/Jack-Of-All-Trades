---
title: "Wave Equation"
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
source_ref: "F1010 Ecuación de Onda (construction and analytic solution), CondicionesDeFrontera (vibrating string); Zill & Cullen §12.2, §12.4"
tags: [differential-equations, pde]
---
## Definition
The one-dimensional **wave equation** for the transverse displacement $u(x,t)$ of a string is
$$\frac{\partial^2u}{\partial t^2}=a^2\frac{\partial^2u}{\partial x^2},\qquad a^2=\frac{T}{\rho},$$
with tension $T$ and linear density $\rho$; $a$ is the wave speed. In $n$ dimensions, $u_{tt}=a^2\nabla^2u$.

## Properties
### Derivation (small vibrations)
Assumptions: small amplitude, purely vertical motion, no friction, weight negligible against tension, tension of constant magnitude $T$. On an element $[x,x+\Delta x]$ the tension acts tangentially at angles $\theta_1,\theta_2$. No horizontal motion gives $T\cos\theta_1=T\cos\theta_2$. Vertically, Newton's law gives
$$\rho\,\Delta x\,u_{tt}=T\sin\theta_2-T\sin\theta_1\approx T\left(\tan\theta_2-\tan\theta_1\right)=T\left[u_x(x+\Delta x,t)-u_x(x,t)\right],$$
using $\sin\theta\approx\tan\theta=u_x$ for small angles. Divide by $\Delta x$ and let $\Delta x\to0$: $\rho u_{tt}=Tu_{xx}$.

### Fixed ends, released from rest
Problem: $u(0,t)=u(L,t)=0$, $u(x,0)=f(x)$, $u_t(x,0)=g(x)$. [[Separation of Variables (PDE)]] with $u=X(x)T(t)$ gives $X''+\lambda X=0$, $T''+\lambda a^2T=0$. The boundary conditions force $\lambda_n=(n\pi/L)^2$, $X_n=\sin\frac{n\pi x}{L}$ ([[Boundary Value Problem]]), and
$$u(x,t)=\sum_{n=1}^{\infty}\left(A_n\cos\frac{n\pi at}{L}+B_n\sin\frac{n\pi at}{L}\right)\sin\frac{n\pi x}{L},$$
$$A_n=\frac2L\int_0^Lf(x)\sin\frac{n\pi x}{L}dx,\qquad B_n=\frac{2}{n\pi a}\int_0^Lg(x)\sin\frac{n\pi x}{L}dx .$$
The $A_n$ are the Fourier **sine** coefficients of $f$ (see [[Fourier Series]]). Starting from rest ($g=0$) gives $B_n=0$.

<!-- ADDED: canonical, not in course sources -->
### Normal modes
Each term is a standing wave with frequency $\omega_n=\frac{n\pi a}{L}$; the fundamental $\frac{a}{2L}$ Hz sets the pitch of a guitar string and the overtones are integer multiples.

### d'Alembert's solution
<!-- ADDED: canonical, not in source notes -->
On the whole line, $u=F(x-at)+G(x+at)$ (two travelling waves); with $u(x,0)=f$, $u_t(x,0)=g$:
$$u(x,t)=\frac{f(x-at)+f(x+at)}{2}+\frac{1}{2a}\int_{x-at}^{x+at}g(s)\,ds .$$

## Examples
Plucked at one mode: $f(x)=\sin\frac{\pi x}{L}$, $g=0$. Then $A_1=1$, all other coefficients vanish, and $u=\sin\frac{\pi x}{L}\cos\frac{\pi at}{L}$.

## See also
[[Separation of Variables (PDE)]], [[Boundary Value Problem]], [[Fourier Series]], [[Heat Equation]], [[Laplace's Equation]]
