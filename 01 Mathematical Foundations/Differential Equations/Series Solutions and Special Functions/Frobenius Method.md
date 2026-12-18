---
title: "Frobenius Method"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "3. Método de series de potencias"
unit: "Series Solutions and Special Functions"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1010 SeriesFrobeniusYFuncBessel (homework), Series de potencias y Frobenius (Canvas page), F1010 Funciones especiales Bessel (handwritten); Zill & Cullen §6.3"
tags: [differential-equations, series-solutions]
---
## Definition
If $x_0=0$ is a [[Ordinary and Singular Points|regular singular point]] of $y''+P(x)y'+Q(x)y=0$, write $xP(x)=\sum p_nx^n$ and $x^2Q(x)=\sum q_nx^n$. Look for a **generalized power series**
$$y=x^r\sum_{n=0}^{\infty}c_nx^n=\sum_{n=0}^{\infty}c_nx^{n+r},\qquad c_0\neq0 .$$
The lowest power gives the **indicial equation**
$$r(r-1)+p_0\,r+q_0=0,$$
whose roots $r_1\ge r_2$ (real case) are the **exponents** at the singular point; higher powers give a recurrence for $c_n$.

**Theorem (Frobenius).** There is always a solution $y_1=x^{r_1}\sum c_nx^n$, convergent on $0<x<\rho$ ($\rho$ = distance to the next singular point). The second solution depends on $r_1-r_2$:
1. $r_1-r_2\notin\mathbb Z$: $y_2=x^{r_2}\sum b_nx^n$.
2. $r_1=r_2$: $y_2=y_1\ln x+x^{r_1}\sum_{n\ge1}b_nx^n$ (always logarithmic).
3. $r_1-r_2\in\mathbb Z_{>0}$: $y_2=C\,y_1\ln x+x^{r_2}\sum b_nx^n$, where $C$ may be $0$.

## Properties
### Origin of the indicial equation
Near $0$, $P\approx p_0/x$ and $Q\approx q_0/x^2$, so the equation looks like the [[Cauchy-Euler Equation]] $x^2y''+p_0xy'+q_0y=0$, whose solutions are $x^r$ with exactly this $r$. Frobenius corrects $x^r$ by a power series.

<!-- ADDED: canonical, not in course sources -->
### Why the cases arise
The recurrence has the form $F(n+r)c_n=(\text{combination of }c_0,\dots,c_{n-1})$ with $F(r)=r(r-1)+p_0r+q_0$. For $r=r_1$, $F(n+r_1)\ne0$ for all $n\ge1$, so $y_1$ always exists. For $r=r_2$ the factor $F(n+r_2)$ vanishes when $n=r_1-r_2$: if the right side is also zero, $c_n$ is free and a second series exists ($C=0$); otherwise a logarithm is forced. A second solution can always be produced by [[Reduction of Order]].

### Practical steps
1. Check the point is regular singular. 2. Substitute, shift indices, collect $x^{r}$ (indicial) and $x^{n+r}$ (recurrence). 3. Solve with $r_1$; then try $r_2$ and watch for the blocking index.

## Examples
**$x^2y''-2xy'+\left(\tfrac54+x^2\right)y=0$** (F1010 homework). $p_0=-2$, $q_0=\tfrac54$: $r^2-3r+\tfrac54=0$, $r=\tfrac52,\tfrac12$ (case 3, difference 2). With $r=\tfrac52$ the recurrence $[(n+r)(n+r-1)-2(n+r)+\tfrac54]c_n=-c_{n-2}$ becomes $n(n+2)c_n=-c_{n-2}$, odd terms vanish, and
$$y_1=a_0\,x^{5/2}\sum_{n=0}^{\infty}\left(-\tfrac14\right)^n\frac{x^{2n}}{(n+1)(n!)^2}.$$

**Bessel's equation** gives $r=\pm\nu$ and the functions $J_{\pm\nu}$; see [[Bessel Functions]].

## See also
[[Ordinary and Singular Points]], [[Power Series Solutions of ODEs]], [[Cauchy-Euler Equation]], [[Bessel Functions]], [[Reduction of Order]], [[Gamma Function]]
