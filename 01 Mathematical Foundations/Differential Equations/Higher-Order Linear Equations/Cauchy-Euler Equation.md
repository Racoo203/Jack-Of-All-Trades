---
title: "Cauchy-Euler Equation"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "2. Ecuaciones diferenciales ordinarias de segundo orden"
unit: "Higher-Order Linear Equations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1010 S3_A3 Ecuación diferencial de Cauchy-Euler, Quiz AC5; Zill & Cullen §4.7"
tags: [differential-equations, second-order-odes, linear-odes]
---
## Definition
The **Cauchy–Euler (equidimensional) equation** is
$$x^2y''+a\,xy'+b\,y=0,\qquad x>0,$$
with constants $a,b$: the power of $x$ in each coefficient equals the order of the derivative. The substitution $x=e^t$ ($t=\ln x$) turns it into the constant-coefficient equation
$$\frac{d^2y}{dt^2}+(a-1)\frac{dy}{dt}+b\,y=0,$$
with characteristic (indicial) equation $m^2+(a-1)m+b=0$. Equivalently, try $y=x^m$ directly.

| Roots | Solution |
|---|---|
| real $m_1\neq m_2$ | $y=c_1x^{m_1}+c_2x^{m_2}$ |
| repeated $m$ | $y=(c_1+c_2\ln x)\,x^m$ |
| $p\pm qi$ | $y=x^p\left[c_1\cos(q\ln x)+c_2\sin(q\ln x)\right]$ |

## Properties
### The change of variable
With $t=\ln x$, $\frac{dt}{dx}=\frac1x$: $y'=\frac1x\frac{dy}{dt}$ and $y''=\frac{1}{x^2}\left(\frac{d^2y}{dt^2}-\frac{dy}{dt}\right)$. So $x^2y''=\ddot y-\dot y$ and $xy'=\dot y$, and the equation becomes $\ddot y+(a-1)\dot y+by=0$. Each case of [[Homogeneous Linear ODE with Constant Coefficients]] translates back via $e^{mt}=x^m$, $te^{mt}=x^m\ln x$.

### Direct substitution
$y=x^m$ gives $x^m\left[m(m-1)+am+b\right]=0$, the same equation $m^2+(a-1)m+b=0$.

<!-- ADDED: canonical, not in course sources -->
### Where it shows up
$x=0$ is a regular singular point, so this is the model case of the [[Frobenius Method]]: its indicial equation is exactly the one above. It appears in separation of variables in polar and spherical coordinates (e.g. $r^2R''+rR'-n^2R=0$ for [[Laplace's Equation]] in a disc, solutions $r^{\pm n}$). For $x<0$ replace $x$ by $\lvert x\rvert$. Nonhomogeneous versions are solved by [[Variation of Parameters]] after dividing by $x^2$.

## Examples
- $x^2y''-2y=0$: $m^2-m-2=0$, $m=2,-1$, $y=c_1x^2+c_2x^{-1}$.
- $x^2y''+xy'+4y=0$: $m^2+4=0$, $y=c_1\cos(2\ln x)+c_2\sin(2\ln x)$.
- $x^2y''+3xy'=0$, $y(1)=0$, $y'(1)=4$: $m^2+2m=0$, $y=c_1+c_2x^{-2}$, $y'(1)=-2c_2=4$, so $y=2-2x^{-2}$.
- $xy''+y'=0$ (multiply by $x$): $m^2=0$, $y=c_1+c_2\ln x$.

## See also
[[Homogeneous Linear ODE with Constant Coefficients]], [[Reduction of Order]], [[Frobenius Method]], [[Laplace's Equation]], [[Linear Ordinary Differential Equation]]
