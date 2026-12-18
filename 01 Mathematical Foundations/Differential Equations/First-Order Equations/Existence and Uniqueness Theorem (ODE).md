---
title: "Existence and Uniqueness Theorem (ODE)"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "1. Ecuaciones diferenciales ordinarias de primer orden"
unit: "First-Order Equations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Zill & Cullen §1.2; MA1002B ma1002b-11 (existence for linear systems); canonical (Picard–Lindelöf)"
tags: [differential-equations, existence-uniqueness]
---
## Definition
**Theorem (Picard–Lindelöf).** Consider the IVP $y'=f(x,y)$, $y(x_0)=y_0$. If $f$ and $\partial f/\partial y$ are continuous on a rectangle $R=\{\lvert x-x_0\rvert\le a,\ \lvert y-y_0\rvert\le b\}$, then there is $h>0$ such that the IVP has exactly one solution on $[x_0-h,x_0+h]$.

The same statement holds for systems $\mathbf x'=\mathbf f(t,\mathbf x)$ with the Jacobian $\partial\mathbf f/\partial\mathbf x$ in place of $\partial f/\partial y$.

**Linear case (global).** For $y^{(n)}+a_{n-1}(x)y^{(n-1)}+\dots+a_0(x)y=g(x)$ (or $\mathbf x'=A(t)\mathbf x+\mathbf f(t)$) with continuous coefficients on an interval $I\ni x_0$, the IVP has a unique solution defined on **all of** $I$.

## Properties
### Proof idea
<!-- ADDED: canonical, not in source notes -->
The IVP is equivalent to the integral equation $y(x)=y_0+\int_{x_0}^x f(s,y(s))\,ds$. Continuity of $\partial f/\partial y$ on the compact $R$ gives a Lipschitz bound $\lvert f(x,y_1)-f(x,y_2)\rvert\le L\lvert y_1-y_2\rvert$. Then the map $T[y](x)=y_0+\int_{x_0}^x f(s,y(s))ds$ is a [[Contraction Mapping]] on continuous functions over a short enough interval ($hL<1$, and $h\le\min(a,b/M)$ with $M=\max_R\lvert f\rvert$ to stay inside $R$), so it has a unique fixed point. The fixed point is the limit of the **Picard iterates** $y_{k+1}=T[y_k]$, $y_0(x)\equiv y_0$.

<!-- ADDED: canonical, not in course sources -->
### Why each hypothesis matters
- Without continuity of $\partial f/\partial y$, uniqueness can fail: $y'=3y^{2/3}$, $y(0)=0$ has $y\equiv0$ and $y=x^3$ (and infinitely many spliced solutions). Here $\partial f/\partial y=2y^{-1/3}$ blows up at $y=0$.
- The interval can be short even for smooth $f$: $y'=y^2$, $y(0)=1$ has $y=1/(1-x)$, which exists only for $x<1$ (finite-time blow-up). The global statement needs linearity.

### Consequences used later
- Distinct solution curves of $y'=f(x,y)$ never cross, and trajectories of an autonomous system never cross in the [[Phase Plane]].
- For a linear $n$-th order equation, the solutions form an $n$-dimensional vector space ([[Linear Ordinary Differential Equation]]), and a system with continuous $A(t)$ has a fundamental set of solutions ([[Linear Systems of ODEs]]).

## Examples
Picard iterates for $y'=y$, $y(0)=1$: $y_1=1+x$, $y_2=1+x+\tfrac{x^2}{2}$, …, $y_k=\sum_{j\le k}x^j/j!\to e^{x}$.

## See also
[[Ordinary Differential Equation]], [[Contraction Mapping]], [[Linear Ordinary Differential Equation]], [[Linear Systems of ODEs]], [[Phase Plane]]
