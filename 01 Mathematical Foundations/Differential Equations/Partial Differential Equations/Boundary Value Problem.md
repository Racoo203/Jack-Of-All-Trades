---
title: "Boundary Value Problem"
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
source_ref: "F1010 CondicionesDeFrontera; MA1002B Solución numérica de ED ordinarias con valor en la frontera (Canvas page); Zill & Cullen §5.2, §12.1"
tags: [differential-equations, pde, boundary-value-problems]
---
## Definition
A **boundary value problem** (BVP) prescribes conditions at two or more points instead of at one, e.g.
$$y''+P(x)y'+Q(x)y=g(x),\qquad y(a)=y_a,\ y(b)=y_b .$$
Unlike an IVP, a BVP may have a unique solution, none, or infinitely many. An **eigenvalue problem** is a homogeneous BVP depending on a parameter $\lambda$, such as $X''+\lambda X=0$, $X(0)=X(L)=0$: the **eigenvalues** are the $\lambda$ with nonzero solutions (**eigenfunctions**).

## Properties
### The basic eigenvalue problem
For $X''+\lambda X=0$, $X(0)=X(L)=0$:
- $\lambda<0$ or $\lambda=0$: only $X\equiv0$ (shown in [[Separation of Variables (PDE)]]).
- $\lambda=\alpha^2>0$: $X=A\cos\alpha x+B\sin\alpha x$; $X(0)=0\Rightarrow A=0$; $X(L)=B\sin\alpha L=0$ with $B\ne0$ needs $\alpha L=n\pi$.
So $\lambda_n=\left(\frac{n\pi}{L}\right)^2$, $X_n=\sin\frac{n\pi x}{L}$, $n=1,2,\dots$ Other end conditions change the spectrum: $X'(0)=X'(L)=0$ gives $\lambda_n=(n\pi/L)^2$ with $n\ge0$ and $X_n=\cos\frac{n\pi x}{L}$; periodic conditions on $[-L,L]$ give both.

### Orthogonality
<!-- ADDED: canonical, not in source notes -->
Eigenfunctions for different eigenvalues are orthogonal: $\int_0^L\sin\frac{n\pi x}{L}\sin\frac{m\pi x}{L}dx=0$ for $n\ne m$. This is the simplest **Sturm–Liouville** problem $(p\,y')'+(q+\lambda w)y=0$, whose eigenfunctions are orthogonal with weight $w$; Legendre, Hermite, Laguerre ([[Orthogonal Polynomials]]) and Bessel ([[Bessel Functions]]) all arise this way. Orthogonality is what lets the coefficients of a series solution be computed one at a time, as in [[Fourier Series]].

### Non-uniqueness example
$y''+y=0$, $y(0)=0$, $y(\pi)=0$ has the infinite family $y=c\sin x$; with $y(\pi)=1$ it has no solution; with $y(\pi/2)=1$ it has exactly one ($\sin x$).

### Numerical solution (MA1002B Module 4)
<!-- ADDED: canonical, not in source notes -->
- **Shooting:** treat the missing initial slope $s=y'(a)$ as unknown, integrate the IVP (e.g. with [[Runge-Kutta Methods]]) and adjust $s$ (secant/bisection) until $y(b;s)=y_b$.
- **Finite differences:** on a grid $x_i=a+ih$, replace $y''\approx\frac{y_{i+1}-2y_i+y_{i-1}}{h^2}$ and $y'\approx\frac{y_{i+1}-y_{i-1}}{2h}$; a linear BVP becomes a tridiagonal linear system with error $O(h^2)$.

## Examples
Fixed-end string or rod: $\lambda_n=(n\pi/L)^2$ produce the normal modes of the [[Wave Equation]] and the decaying modes of the [[Heat Equation]].

## See also
[[Separation of Variables (PDE)]], [[Wave Equation]], [[Heat Equation]], [[Fourier Series]], [[Orthogonal Polynomials]], [[Runge-Kutta Methods]], [[Eigenvalues and Eigenvectors]]
