---
title: "Taylor's Theorem"
domain: "Mathematical Foundations"
course: "Real Analysis"
unit: "Differentiation"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [real-analysis, differentiation, approximation]
---
## Definition
**Taylor's theorem with Lagrange remainder.** Let $f$ have $n$ continuous derivatives on the closed interval between $a$ and $x$, and an $(n+1)$-th derivative on the open interval. Then
$$f(x)=\underbrace{\sum_{k=0}^{n}\frac{f^{(k)}(a)}{k!}(x-a)^k}_{T_n(x)}+\underbrace{\frac{f^{(n+1)}(\xi)}{(n+1)!}(x-a)^{n+1}}_{R_n(x)}$$
for some $\xi$ strictly between $a$ and $x$. $T_n$ is the **Taylor polynomial** of degree $n$ at $a$ (Maclaurin polynomial if $a=0$).

**Several variables, second order.** If $f\in C^2$ on an open set containing the segment from $\mathbf a$ to $\mathbf a+\mathbf h$, then for some $\theta\in(0,1)$
$$f(\mathbf a+\mathbf h)=f(\mathbf a)+\nabla f(\mathbf a)\cdot\mathbf h+\tfrac12\,\mathbf h^TH_f(\mathbf a+\theta\mathbf h)\,\mathbf h,$$
where $H_f$ is the [[Hessian Matrix]]. Hence also $f(\mathbf a+\mathbf h)=f(\mathbf a)+\nabla f(\mathbf a)\cdot\mathbf h+\tfrac12\mathbf h^TH_f(\mathbf a)\mathbf h+o(\lVert\mathbf h\rVert^2)$.

## Properties
### Proof (one variable)
Fix $x\neq a$ and choose the constant $K$ so that
$$g(t)=f(x)-\sum_{k=0}^{n}\frac{f^{(k)}(t)}{k!}(x-t)^k-K(x-t)^{n+1}$$
satisfies $g(a)=0$. Also $g(x)=0$. By [[Rolle's Theorem]] there is $\xi$ between $a$ and $x$ with $g'(\xi)=0$. Differentiating the sum, the terms telescope:
$$g'(t)=-\frac{f^{(n+1)}(t)}{n!}(x-t)^n+K(n+1)(x-t)^n .$$
So $g'(\xi)=0$ gives $K=\frac{f^{(n+1)}(\xi)}{(n+1)!}$, and $g(a)=0$ is the claimed formula. The case $n=0$ is the [[Mean Value Theorem]].

### Proof (several variables)
Let $g(t)=f(\mathbf a+t\mathbf h)$. By the [[Chain Rule (Multivariable)]], $g'(t)=\nabla f\cdot\mathbf h$ and $g''(t)=\mathbf h^TH_f\,\mathbf h$, both evaluated at $\mathbf a+t\mathbf h$. The one-variable theorem with $n=1$ on $[0,1]$ gives $g(1)=g(0)+g'(0)+\tfrac12g''(\theta)$. The $o(\lVert\mathbf h\rVert^2)$ form follows from continuity of $H_f$.

### Other remainder forms
- Integral: $R_n(x)=\frac1{n!}\int_a^xf^{(n+1)}(t)(x-t)^n\,dt$, for $f\in C^{n+1}$; proved by repeated integration by parts.
- Peano: $R_n(x)=o\big((x-a)^n\big)$ as $x\to a$, needing only $f^{(n)}(a)$ to exist.

### Error bound
If $\lvert f^{(n+1)}\rvert\le M$ between $a$ and $x$, then $\lvert f(x)-T_n(x)\rvert\le\frac{M}{(n+1)!}\lvert x-a\rvert^{n+1}$.

### Taylor series and analyticity
$f$ equals its Taylor series exactly where $R_n(x)\to0$. That holds for $e^x$, $\sin x$ and $\cos x$ on all of $\mathbb R$. A smooth function need not be analytic: $f(x)=e^{-1/x^2}$ (with $f(0)=0$) has every derivative $0$ at $0$, so its Maclaurin series is identically $0$. Power-series methods for ODEs ([[Power Series Solutions of ODEs]]) assume analytic coefficients for this reason.

### Uses
- Second-order optimality conditions: [[Optimality Conditions (Unconstrained)]].
- [[Newton's Method (Optimization)]] minimizes the quadratic Taylor model.
- [[Linearization]] of nonlinear systems.
- Error orders of numerical schemes such as [[Euler's Method]] and [[Runge-Kutta Methods]].

## Examples
**One variable.** $e^{0.1}\approx T_2(0.1)=1+0.1+0.005=1.105$. Since $e^\xi<e^{0.1}<3$, the error is at most $\frac{3}{3!}(0.1)^3=0.0005$; the true value is $1.10517$, so the actual error is $0.00017$.

**Two variables.** At the origin, $f(x,y)=e^x\cos y$ has $\nabla f=\langle1,0\rangle$ and $H=\begin{pmatrix}1&0\\0&-1\end{pmatrix}$. So $e^x\cos y\approx1+x+\tfrac12(x^2-y^2)$, and the quadratic part is a saddle.

## See also
[[Mean Value Theorem]], [[Rolle's Theorem]], [[Hessian Matrix]], [[Tangent Plane and Linear Approximation]], [[Optimality Conditions (Unconstrained)]], [[Power Series Solutions of ODEs]]
