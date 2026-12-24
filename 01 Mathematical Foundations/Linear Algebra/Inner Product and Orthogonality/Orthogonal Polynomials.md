---
title: "Orthogonal Polynomials"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Inner Product and Orthogonality"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 2.7; MA1036 Actividades retadoras (Legendre, Hermite, Laguerre); F1010 Actividades retadoras (same projects) and Polinomios ortogonales page (Zill & Cullen §6.4)"
tags: [linear-algebra, orthogonality, special-functions]
---
## Definition
Given an interval $I$ and a weight $w(x)>0$ on it, the [[Inner Product Space|inner product]] $\langle f,g\rangle_w=\int_I f(x)g(x)w(x)\,dx$ makes the polynomials an inner product space. A sequence $p_0,p_1,p_2,\dots$ with $\deg p_n=n$ and $\langle p_n,p_m\rangle_w=0$ for $n\neq m$ is a family of **orthogonal polynomials**. Up to scaling it is unique: it is what the [[Gram-Schmidt Process]] produces from $1,x,x^2,\dots$.

The three families in the course's challenge projects:

| Family | Interval | Weight | Rodrigues-type formula (course convention) | First terms |
|---|---|---|---|---|
| Legendre $P_n$ | $[-1,1]$ | $1$ | $P_n=\dfrac{1}{2^nn!}\dfrac{d^n}{dx^n}(x^2-1)^n$ | $1,\ x,\ \tfrac12(3x^2-1),\ \tfrac12(5x^3-3x)$ |
| Hermite $H_n$ | $\mathbb{R}$ | $e^{-x^2/2}$ | $H_n=(-1)^ne^{x^2/2}\dfrac{d^n}{dx^n}e^{-x^2/2}$ | $1,\ x,\ x^2-1,\ x^3-3x$ |
| Laguerre $L_n$ | $[0,\infty)$ | $e^{-x}$ | $L_n=(-1)^ne^{x}\dfrac{d^n}{dx^n}(x^ne^{-x})$ | $1,\ x-1,\ x^2-4x+2,\ x^3-9x^2+18x-6$ |

Notation: the Hermite convention here is the "probabilists'" one (monic, weight $e^{-x^2/2}$), not the physicists' $e^{-x^2}$ version; the Laguerre convention is monic, i.e. $(-1)^nn!$ times the usual normalized $L_n$ (whose leading coefficient is $(-1)^n/n!$).

## Properties
### Orthogonal to all lower-degree polynomials
If $\{p_k\}$ is orthogonal and $\deg q<m$, then $\langle q,p_m\rangle=0$: since $p_0,\dots,p_{m-1}$ is a basis of $P_{m-1}$ (one of each degree, see [[Basis and Dimension]]), $q=\sum_{k<m}c_kp_k$ and each term is orthogonal to $p_m$. (This is Phase 2, Activity 1 of the Legendre project.)

### Legendre orthogonality from Rodrigues' formula
For $m<n$, integrate $\langle x^m,\frac{d^n}{dx^n}(x^2-1)^n\rangle$ by parts $m+1$ times. Each boundary term contains a derivative of order $<n$ of $(x^2-1)^n=(x-1)^n(x+1)^n$, which vanishes at $\pm1$; after $m+1$ steps the factor $\frac{d^{m+1}}{dx^{m+1}}x^m=0$. So $P_n\perp P_{m}$ for every $m<n$ by the previous property. Norms: $\langle P_n,P_n\rangle=\dfrac{2}{2n+1}$.

### Parity
$P_n,H_n$ are even for even $n$ and odd for odd $n$ (only powers of the same parity appear), because the weight and interval are symmetric. So, for example, $\langle xP_n,P_n\rangle=\int_{-1}^1x\,P_n^2\,dx=0$: the integrand is odd.

### Three-term recurrence
Every orthogonal family satisfies $p_{n+1}=(a_nx+b_n)p_n-c_np_{n-1}$ because $xp_n$ is orthogonal to every polynomial of degree $<n-1$. For Legendre:
$$(n+1)P_{n+1}(x)=(2n+1)\,x\,P_n(x)-n\,P_{n-1}(x).$$
For the monic Hermite: $H_{n+1}=xH_n-nH_{n-1}$.

### Differential equations
Each family solves a second-order linear ODE with variable coefficients, which the projects derive from the Rodrigues formula by repeated differentiation of $w=(x^2-1)^n$ (Leibniz rule):
- Legendre: $(1-x^2)y''-2xy'+n(n+1)y=0$
- Hermite (probabilists'): $y''-xy'+ny=0$
- Laguerre: $xy''+(1-x)y'+ny=0$

### Series origin
<!-- ADDED: F1010 (series solutions and special functions) -->
F1010 meets the same families as solutions of variable-coefficient ODEs. About the ordinary point $0$ ([[Power Series Solutions of ODEs]]), the Hermite equation in the physicists' form $y''-2xy'+2\alpha y=0$ has the recurrence $c_{n+2}=\frac{2(n-\alpha)}{(n+2)(n+1)}c_n$, which truncates to a polynomial exactly when $\alpha=n$ is a non-negative integer. Those are the physicists' polynomials $H_n^{\text{phys}}(x)=2^{n/2}H_n(\sqrt2\,x)$ in terms of the probabilists' $H_n$ above. Legendre's equation has regular singular points at $\pm1$ ([[Ordinary and Singular Points]]); only for integer $n$ is there a solution bounded at both ends, and it is $P_n$. Laguerre's equation has a regular singular point at $0$ with exponent $r=0$ ([[Frobenius Method]]). In [[Separation of Variables (PDE)]] these equations arise as eigenvalue problems ([[Boundary Value Problem]]), which is the deeper reason the solutions are orthogonal.

### Why they matter
Best polynomial approximation in $L^2_w$ is the [[Orthogonal Projection]] $\sum_k\frac{\langle f,p_k\rangle}{\langle p_k,p_k\rangle}p_k$, with no linear system to solve. They are also the nodes of Gaussian quadrature, the separation-of-variables solutions in physics (Legendre: spherical problems; Hermite: quantum harmonic oscillator; Laguerre: hydrogen atom), and, for Hermite, the natural basis for functions of a standard normal variable.

## Examples
Gram-Schmidt on $1,x,x^2$ in $C[-1,1]$ with $w=1$: $w_0=1$; $\langle x,1\rangle=0\Rightarrow w_1=x$; $\langle x^2,1\rangle=\tfrac23$, $\langle1,1\rangle=2$, $\langle x^2,x\rangle=0\Rightarrow w_2=x^2-\tfrac13$. Rodrigues: $P_2=\tfrac18\frac{d^2}{dx^2}(x^2-1)^2=\tfrac18(12x^2-4)=\tfrac12(3x^2-1)=\tfrac32w_2$ ✓. And $\langle P_2,P_2\rangle=\int_{-1}^1\tfrac14(3x^2-1)^2dx=\tfrac25=\tfrac{2}{2\cdot2+1}$ ✓.
Recurrence check, $n=1$: $2P_2=3xP_1-P_0=3x^2-1$ ✓.

## See also
[[Gram-Schmidt Process]], [[Inner Product Space]], [[Orthogonal Projection]], [[Orthonormal Basis]], [[Normal distribution]], [[Power Series Solutions of ODEs]], [[Frobenius Method]], [[Bessel Functions]], [[Numerical Integration]]
