---
title: "Holomorphic Function"
domain: "Mathematical Foundations"
course: "Complex Analysis"
course_name: "Mathematical Methods for Physics"
unit: "Complex Functions"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Unit 2 contents (cálculo de variable compleja); F1009 examen integrador"
tags: [complex-analysis, holomorphic]
---
## Definition
Let $U\subseteq\mathbb{C}$ be open. $f:U\to\mathbb{C}$ is **complex differentiable** at $z_0$ if
$$f'(z_0)=\lim_{h\to0}\frac{f(z_0+h)-f(z_0)}{h}$$
exists, with $h\to0$ through **complex** values from every direction. $f$ is **holomorphic** (analytic) on $U$ if it is complex differentiable at every point of $U$. It is **entire** if it is holomorphic on all of $\mathbb{C}$.

## Properties
### Cauchy–Riemann equations
Write $f=u+iv$. If $f'(z_0)$ exists, then at $z_0$
$$u_x=v_y,\qquad u_y=-v_x,\qquad f'(z_0)=u_x+iv_x .$$
*Proof.* Take $h$ real: $f'=u_x+iv_x$. Take $h=ik$ imaginary: $f'=\frac{1}{i}(u_y+iv_y)=v_y-iu_y$. Equate real and imaginary parts.
*Converse.* If $u,v$ have continuous first partials on $U$ satisfying CR, then $f$ is holomorphic on $U$. CR equations without continuity of the partials (or at least differentiability of $u,v$) are not enough.
In polar form: $u_r=\frac1rv_\theta$, $v_r=-\frac1ru_\theta$.

### Rules
Sums, products, quotients (where the denominator is nonzero) and compositions of holomorphic functions are holomorphic, with the usual derivative rules, because the limit definition is formally the real one. Polynomials, $e^z$, $\sin z$ and $\cos z$ are entire. Rational functions are holomorphic off their poles, and branches of $\log z$ and $z^{1/n}$ are holomorphic off their cuts (see [[Complex Exponential and Logarithm]]).

### Non-examples
$\bar z$, $\operatorname{Re}z$ and $\lvert z\rvert^2$ are nowhere holomorphic, although they are smooth as functions of $(x,y)$. For $\bar z$: $u=x$, $v=-y$, $u_x=1\neq-1=v_y$. ($\lvert z\rvert^2$ satisfies CR only at $0$.)

### Rigidity (consequences proved via Cauchy's theorems)
A holomorphic function is infinitely differentiable and equals its Taylor series on every disc inside its domain ([[Cauchy's Integral Formula]]). $u$ and $v$ are **harmonic**: from CR, $u_{xx}=v_{yx}=v_{xy}=-u_{yy}$, so $\nabla^2u=0$. Zeros are isolated unless $f\equiv0$ (identity theorem). A bounded entire function is constant (Liouville). $\lvert f\rvert$ has no interior maximum unless $f$ is constant (maximum modulus principle).

### Geometric meaning
Near $z_0$, $f(z_0+h)\approx f(z_0)+f'(z_0)h$: locally a rotation by $\arg f'(z_0)$ and a scaling by $\lvert f'(z_0)\rvert$. So holomorphic maps with $f'\neq0$ preserve angles ([[Conformal Mapping]]). The real Jacobian is $\begin{pmatrix}u_x&-v_x\\v_x&u_x\end{pmatrix}$, with determinant $\lvert f'\rvert^2$.

## Examples
$f(z)=z^2=(x^2-y^2)+i(2xy)$: $u_x=2x=v_y$ and $u_y=-2y=-v_x$ ✓, and $f'=u_x+iv_x=2x+2iy=2z$.
$f(z)=x^2+iy^2$: $u_x=2x$, $v_y=2y$, $u_y=0=-v_x$. So CR holds only on the line $y=x$. The function is complex differentiable there but holomorphic nowhere (no open set).

## See also
[[Complex Numbers]], [[Complex Exponential and Logarithm]], [[Cauchy's Integral Theorem]], [[Cauchy's Integral Formula]], [[Conformal Mapping]], [[Laurent Series]]
