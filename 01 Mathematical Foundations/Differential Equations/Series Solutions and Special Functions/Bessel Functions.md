---
title: "Bessel Functions"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "4. Funciones especiales"
unit: "Series Solutions and Special Functions"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1010 Funciones especiales - Bessel (handwritten lecture notes), SeriesFrobeniusYFuncBessel, Separacion (cylindrical Helmholtz), Assignment AC8 Funciones de Bessel; Zill & Cullen §6.4"
tags: [differential-equations, special-functions, series-solutions]
---
## Definition
**Bessel's equation of order $\nu\ge0$:**
$$x^2y''+xy'+(x^2-\nu^2)y=0 .$$
$x=0$ is a regular singular point with indicial equation $r^2-\nu^2=0$, $r=\pm\nu$. The [[Frobenius Method]] with $r=\nu$ and $c_0=\frac{1}{2^\nu\Gamma(1+\nu)}$ gives the **Bessel function of the first kind**
$$J_\nu(x)=\sum_{n=0}^{\infty}\frac{(-1)^n}{n!\,\Gamma(1+\nu+n)}\left(\frac x2\right)^{2n+\nu},$$
convergent for all $x$ (on $x>0$ when $\nu$ is not an integer). $J_{-\nu}$ is defined by the same series with $-\nu$.

**General solution.**
- $\nu\notin\mathbb Z$: $y=c_1J_\nu(x)+c_2J_{-\nu}(x)$.
- Any $\nu$: $y=c_1J_\nu(x)+c_2Y_\nu(x)$, with the **Bessel function of the second kind**
$$Y_\nu(x)=\frac{\cos(\nu\pi)J_\nu(x)-J_{-\nu}(x)}{\sin(\nu\pi)},\qquad Y_n=\lim_{\nu\to n}Y_\nu .$$

## Properties
### Derivation of the series
Substituting $y=\sum c_nx^{n+r}$: $\sum c_n[(n+r)^2-\nu^2]x^{n+r}+\sum c_nx^{n+r+2}=0$. The $x^{r}$ term gives $r=\pm\nu$; the $x^{r+1}$ term gives $c_1(1+2\nu)=0$, so $c_1=0$ for $\nu\ge0$ and all odd coefficients vanish. For $r=\nu$:
$$c_{2n}=-\frac{c_{2n-2}}{2^2n(n+\nu)}\quad\Rightarrow\quad c_{2n}=\frac{(-1)^nc_0}{2^{2n}n!\,(1+\nu)(2+\nu)\cdots(n+\nu)} .$$
Using $\Gamma(1+\nu+n)=(n+\nu)\cdots(1+\nu)\Gamma(1+\nu)$ (see [[Gamma Function]]) and the normalization of $c_0$ collapses the product into the formula above.

### Integer order
For $\nu=n\in\mathbb Z$, $J_{-n}=(-1)^nJ_n$ (the terms with $1/\Gamma(\text{non-positive integer})=0$ drop out), so $J_n,J_{-n}$ are dependent and $Y_n$ (which has a $\ln x$ term and is unbounded at $0$) is needed. This is case 3 of Frobenius with $r_1-r_2=2n$.

### Behaviour and identities
$J_0(0)=1$, $J_\nu(0)=0$ for $\nu>0$, $Y_\nu(x)\to-\infty$ as $x\to0^+$. Each $J_\nu$ oscillates with decaying amplitude, $J_\nu(x)\approx\sqrt{\tfrac{2}{\pi x}}\cos\left(x-\tfrac{\nu\pi}{2}-\tfrac\pi4\right)$ for large $x$, with infinitely many zeros. <!-- ADDED: canonical, not in source notes --> Recurrences: $\frac{d}{dx}[x^\nu J_\nu]=x^\nu J_{\nu-1}$, $\frac{d}{dx}[x^{-\nu}J_\nu]=-x^{-\nu}J_{\nu+1}$, $J_{\nu-1}+J_{\nu+1}=\frac{2\nu}{x}J_\nu$.

### Related equations
- **Modified Bessel** $x^2y''+xy'-(x^2+\nu^2)y=0$: solutions $I_\nu(x)=i^{-\nu}J_\nu(ix)$ and $K_\nu$, non-oscillatory.
- **Parametric form** $x^2y''+xy'+(\alpha^2x^2-\nu^2)y=0$: $y=c_1J_\nu(\alpha x)+c_2Y_\nu(\alpha x)$.
- $u''+bx^mu=0$ reduces to Bessel's equation with $u=x^{1/2}y$ and $w=\frac{2\sqrt b}{m+2}x^{(m+2)/2}$, giving $u=\sqrt x\left[c_1J_{1/(m+2)}(w)+c_2J_{-1/(m+2)}(w)\right]$ (F1010 homework).

### Where they come from
[[Separation of Variables (PDE)]] in cylindrical coordinates: Helmholtz $\nabla^2\psi+k^2\psi=0$ with $\psi=R(\rho)\Theta(\theta)Z(z)$ gives $\rho^2R''+\rho R'+(n^2\rho^2-m^2)R=0$, so $R=EJ_m(n\rho)+FY_m(n\rho)$. Vibrating drums, heat in a cylinder and the radial Schrödinger equation follow the same pattern; boundedness at $\rho=0$ discards $Y_m$, and a boundary condition $R(a)=0$ quantizes $n$ through the zeros of $J_m$.

## Examples
$x^2y''+xy'+(x^2-\tfrac14)y=0$: $\nu=\tfrac12\notin\mathbb Z$, so $y=c_1J_{1/2}+c_2J_{-1/2}$. In closed form $J_{1/2}(x)=\sqrt{\tfrac{2}{\pi x}}\sin x$ and $J_{-1/2}(x)=\sqrt{\tfrac{2}{\pi x}}\cos x$ (using $\Gamma(\tfrac12)=\sqrt\pi$).
$x^2y''+xy'+(x^2-4)y=0$: $\nu=2$, $y=c_1J_2(x)+c_2Y_2(x)$.

## See also
[[Frobenius Method]], [[Gamma Function]], [[Ordinary and Singular Points]], [[Separation of Variables (PDE)]], [[Curvilinear Coordinates]], [[Orthogonal Polynomials]]
