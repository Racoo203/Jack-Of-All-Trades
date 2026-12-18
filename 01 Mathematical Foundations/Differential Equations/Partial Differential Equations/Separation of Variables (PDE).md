---
title: "Separation of Variables (PDE)"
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
source_ref: "F1010 Separacion (notes: linearity, Helmholtz in cylindrical coordinates), CondicionesDeFrontera, CoordenadasCurvilineas-SdV (homework); Zill & Cullen §12.1, §13.1–13.3; Boas ch. 13"
tags: [differential-equations, pde]
---
## Definition
For a **linear homogeneous** PDE $L[u]=0$ (with $L$ linear: $L[c_1u_1+c_2u_2]=c_1L[u_1]+c_2L[u_2]$), **separation of variables** looks for product solutions, e.g. $u(x,t)=X(x)T(t)$. Substituting and dividing by $XT$ splits the equation into a side depending only on $x$ and a side depending only on $t$; both must equal the same **separation constant** $-\lambda$, giving one ODE per variable. Homogeneous boundary conditions turn the spatial ODE into an eigenvalue problem ([[Boundary Value Problem]]); the general solution is a **superposition** $\sum_nX_n(x)T_n(t)$ whose coefficients are fixed by the initial or remaining boundary data, typically as [[Fourier Series]] coefficients.

The classical equations of the course: Laplace $\nabla^2\psi=0$, Poisson $\nabla^2\psi=F$, diffusion $\nabla^2\psi=\frac1\alpha\psi_t$, wave $\nabla^2\psi=\frac{1}{v^2}\psi_{tt}$, Helmholtz $\nabla^2\psi+k^2\psi=0$, and Schrödinger $-\frac{\hbar^2}{2m}\nabla^2\psi+V\psi=i\hbar\psi_t$.

## Properties
### Why a common constant
If $f(x)=g(t)$ for all $x,t$, fixing $t$ shows $f$ is constant, and likewise $g$. So each side equals the same constant.

### Choosing the sign of the constant
With $X(0)=X(L)=0$ (fixed ends), $X''+\lambda X=0$ has nonzero solutions only for $\lambda>0$: for $\lambda=0$, $X=A+Bx$ forces $A=B=0$; for $\lambda=-\mu^2<0$, $X=A\cosh\mu x+B\sinh\mu x$ also forces $A=B=0$. Writing $\lambda=\alpha^2$ from the start anticipates oscillatory solutions, as the course notes remark.

### Superposition is legitimate
Each product $X_nT_n$ satisfies the PDE and the homogeneous boundary conditions; by linearity so does any finite sum, and (with convergence) the infinite series. Non-homogeneous boundary conditions are first removed by subtracting a steady-state solution.

### Coordinates matter
In cylindrical coordinates the Laplacian is $\frac1\rho\partial_\rho(\rho\partial_\rho)+\frac{1}{\rho^2}\partial_\theta^2+\partial_z^2$ (scale factors $1,\rho,1$; see [[Curvilinear Coordinates]]). Separating Helmholtz with $\psi=R(\rho)\Theta(\theta)Z(z)$ uses two constants:
$$Z''-\ell^2Z=0,\qquad\Theta''+m^2\Theta=0,\qquad\rho^2R''+\rho R'+(n^2\rho^2-m^2)R=0,\quad n^2=k^2+\ell^2,$$
so $Z=Ae^{\ell z}+Be^{-\ell z}$, $\Theta=C\cos m\theta+D\sin m\theta$ ($m$ an integer for single-valuedness), $R=EJ_m(n\rho)+FY_m(n\rho)$ ([[Bessel Functions]]). Spherical coordinates give Legendre's equation in $\theta$ ([[Orthogonal Polynomials]]) and a [[Cauchy-Euler Equation]] or spherical Bessel equation in $r$.

## Examples
See [[Wave Equation]] (vibrating string), [[Heat Equation]] (rod with fixed-temperature ends) and [[Laplace's Equation]] (rectangle, disc).

## See also
[[Boundary Value Problem]], [[Wave Equation]], [[Heat Equation]], [[Laplace's Equation]], [[Fourier Series]], [[Bessel Functions]], [[Curvilinear Coordinates]], [[Separable Differential Equation]]
