---
title: "Separable Differential Equation"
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
source_ref: "F1010 S1_A1, S1_A3 Practicando VS, A_VS ¿son separables?, S2-A3 Aplicaciones; Zill & Cullen §2.2"
tags: [differential-equations, first-order-odes]
---
## Definition
A first-order ODE is **separable** if it can be written
$$\frac{dy}{dx}=g(x)\,h(y).$$
**Method.** Where $h(y)\ne0$, divide and integrate both sides:
$$\int\frac{dy}{h(y)}=\int g(x)\,dx+C,$$
then solve for $y$ if possible (otherwise leave the solution implicit). Separately check the **constant solutions** $y\equiv y^*$ with $h(y^*)=0$; they are lost by the division.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Justification
If $y(x)$ solves the ODE and $H'(y)=1/h(y)$, then $\frac{d}{dx}H(y(x))=\frac{y'(x)}{h(y(x))}=g(x)$, so $H(y(x))=G(x)+C$ with $G'=g$. The "multiply by $dx$" manipulation is shorthand for this chain-rule argument.

### Recognising separability
$f(x,y)$ is separable iff it factors as a product of a function of $x$ and a function of $y$. For example, $y'=e^{x+y}=e^xe^y$ is separable; $y'=x+y$ is not (it is [[First-Order Linear Differential Equation|linear]]); $y'=\sin(xy)$ is neither.

### Models that are separable
[[Exponential and Logistic Growth Models]] ($P'=kP$, $P'=kP(N-P)$), [[Newton's Law of Cooling]] ($T'=-k(T-T_a)$), autonomous equations $y'=h(y)$ in general, and the falling-chain and Stefan-radiation activities of F1010.

## Examples
$y'=-x/y$: $\int y\,dy=-\int x\,dx\Rightarrow x^2+y^2=C$ (circles, implicit solution).

$\dfrac{dy}{dx}=\dfrac{y\cos x}{1+2y^2}$, $y(0)=1$: $\int\left(\tfrac1y+2y\right)dy=\int\cos x\,dx\Rightarrow\ln\lvert y\rvert+y^2=\sin x+C$, and $y(0)=1$ gives $C=1$. The constant solution $y\equiv0$ does not satisfy the initial condition.

## See also
[[Ordinary Differential Equation]], [[First-Order Linear Differential Equation]], [[Exponential and Logistic Growth Models]], [[Newton's Law of Cooling]], [[Separation of Variables (PDE)]]
