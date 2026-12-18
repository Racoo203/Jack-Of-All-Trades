---
title: "Euler-Lagrange Equation"
domain: "Optimization & Control"
course: "Optimal Control"
course_code: "MA1002B"
course_name: "Modeling Systems with Differential Equations"
course_unit: "Seminario - Cálculo variacional"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1002B Seminario: Cálculo Variacional (handwritten lecture notes); canonical (Gelfand & Fomin §3–4)"
tags: [calculus-of-variations, optimal-control, optimization]
---
## Definition
**Theorem.** Let $F(x,y,p)$ have continuous partial derivatives up to second order. If $y\in C^2[a,b]$ with $y(a)=A$, $y(b)=B$ is an extremum (even a weak one) of
$$J[y]=\int_a^bF(x,y,y')\,dx,$$
then $y$ satisfies the **Euler–Lagrange equation**
$$\frac{\partial F}{\partial y}-\frac{d}{dx}\frac{\partial F}{\partial y'}=0 .$$
Its solutions are called **extremals**; being an extremal is necessary, not sufficient, for an extremum.

## Properties
### Derivation
Perturb $y+\varepsilon h$ with $h\in C^1$, $h(a)=h(b)=0$. Differentiating under the integral,
$$\delta J[h]=\int_a^b\left(F_y\,h+F_{y'}\,h'\right)dx .$$
Integrate the second term by parts: $\int_a^bF_{y'}h'\,dx=\big[F_{y'}h\big]_a^b-\int_a^b\frac{d}{dx}F_{y'}\,h\,dx$, and the boundary term vanishes because $h(a)=h(b)=0$. So
$$\delta J[h]=\int_a^b\left(F_y-\frac{d}{dx}F_{y'}\right)h\,dx=0\quad\text{for all admissible }h .$$
**Fundamental lemma of the calculus of variations:** if $g$ is continuous and $\int_a^bg\,h\,dx=0$ for every $h\in C^1$ vanishing at the ends, then $g\equiv0$. (If $g(x_0)>0$, take $h\ge0$ a bump supported where $g>0$; the integral would be positive.) Applying it to $g=F_y-\frac{d}{dx}F_{y'}$ gives the equation.

### Special cases (first integrals)
- $F$ does not depend on $y$: $F_{y'}=$ const.
- $F$ does not depend on $x$ (**Beltrami identity**): $F-y'F_{y'}=$ const, because $\frac{d}{dx}(F-y'F_{y'})=-y'\left(F_y-\frac{d}{dx}F_{y'}\right)=0$ along extremals.
- $F$ does not depend on $y'$: $F_y=0$, an algebraic equation (generally no solution meeting both end conditions).

### It is a second-order ODE
Expanding, $F_y-F_{y'x}-F_{y'y}y'-F_{y'y'}y''=0$: a (usually nonlinear) second-order ODE whose two constants are fixed by the two boundary conditions, i.e. a [[Boundary Value Problem]].

### Several functions and mechanics
For $J=\int F(t,q_1,\dots,q_n,\dot q_1,\dots,\dot q_n)dt$ there is one equation per $q_i$. With $F=L=T-V$ (kinetic minus potential energy) they are Lagrange's equations of motion; e.g. $L=\tfrac12m\dot x^2-\tfrac12kx^2$ gives $m\ddot x+kx=0$ ([[Mass-Spring System]]).
<!-- ADDED: canonical, not in source notes -->

## Examples
Shortest path: $F=\sqrt{1+y'^2}$ has no $y$, so $F_{y'}=\frac{y'}{\sqrt{1+y'^2}}=c$, hence $y'$ constant and $y=c_1x+c_2$.
$J=\int_0^1(y'^2+y^2)dx$, $y(0)=0$, $y(1)=1$: $2y-2y''=0$, $y=\frac{\sinh x}{\sinh1}$.

## See also
[[Calculus of Variations]], [[Optimal Control]], [[Pontryagin's Maximum Principle]], [[Boundary Value Problem]], [[Lagrange Multipliers]]
