---
title: "Ordinary Differential Equation"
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
source_ref: "F1010 S1_A1 Introducción a las EDO; Zill & Cullen ch. 1"
tags: [differential-equations, ode-basics]
---
## Definition
A **differential equation** is a relation between an unknown function and its derivatives. It is **ordinary** (ODE) when the unknown depends on a single variable $x$:
$$F\big(x,\,y,\,y',\,y'',\dots,y^{(n)}\big)=0 .$$
The **order** is the highest derivative that appears. A **solution** on an interval $I$ is an $n$-times differentiable $y=\varphi(x)$ that turns the equation into an identity for every $x\in I$. When the unknown depends on several variables and partial derivatives appear, the equation is a PDE (see [[Separation of Variables (PDE)]]).

The ODE is **linear** when it has the form $a_n(x)y^{(n)}+\dots+a_1(x)y'+a_0(x)y=g(x)$, i.e. $y$ and its derivatives appear to the first power with coefficients depending only on $x$ (see [[Linear Ordinary Differential Equation]]); otherwise it is **nonlinear** ($yy''+(y')^2=0$, $y'=y^2$).

## Properties
### General and particular solutions
A **general solution** of an $n$-th order ODE is a family containing $n$ arbitrary constants; a **particular solution** fixes the constants. An **initial value problem** (IVP) prescribes $y(x_0)=y_0,\ y'(x_0)=y_1,\dots,y^{(n-1)}(x_0)=y_{n-1}$, which is exactly enough to fix $n$ constants. Whether that constant choice exists and is unique is the content of the [[Existence and Uniqueness Theorem (ODE)]].
<!-- ADDED: canonical, not in source notes -->
A **singular solution** is one not obtained from the general family for any value of the constants, e.g. $y\equiv0$ for $y'=3y^{2/3}$ next to the family $y=(x+c)^3$.

### Reduction to a first-order system
Any $n$-th order ODE $y^{(n)}=f(x,y,\dots,y^{(n-1)})$ is equivalent to a first-order system for $u_1=y,\ u_2=y',\dots,u_n=y^{(n-1)}$:
$$u_1'=u_2,\ \dots,\ u_{n-1}'=u_n,\ u_n'=f(x,u_1,\dots,u_n).$$
This is how second-order models are fed to [[Euler's Method]] in F1010 and how MA1002B treats everything as a [[Linear Systems of ODEs|system]].

### Classification used in the course
| Type | Form | Method |
|---|---|---|
| Separable | $y'=g(x)h(y)$ | [[Separable Differential Equation]] |
| First-order linear | $y'+P(x)y=Q(x)$ | [[First-Order Linear Differential Equation]] |
| Second-order, $y$ or $x$ missing | $F(x,y',y'')=0$, $F(y,y',y'')=0$ | [[Reduction of Order]] |
| Linear, constant coefficients | $y''+ay'+by=R(x)$ | [[Homogeneous Linear ODE with Constant Coefficients]], [[Method of Undetermined Coefficients]], [[Variation of Parameters]] |
| Cauchy–Euler | $x^2y''+axy'+by=0$ | [[Cauchy-Euler Equation]] |
| Variable coefficients | $y''+P(x)y'+Q(x)y=0$ | [[Power Series Solutions of ODEs]], [[Frobenius Method]] |

## Examples
$y'=y$ is first order. Separating, $\int dy/y=\int dx$ gives $\ln\lvert y\rvert=x+k$, so the general solution is $y=ce^{x}$ (one constant). The particular solution with $c=-\tfrac12$ is $y=-\tfrac12e^{x}$; the IVP $y(0)=3$ picks $c=3$. Further examples of order: $y'=\cos x$ (1), $y''+4y=4e^{x}$ (2), $x^2y''+xy'+y=2$ (2).

## See also
[[Separable Differential Equation]], [[First-Order Linear Differential Equation]], [[Linear Ordinary Differential Equation]], [[Existence and Uniqueness Theorem (ODE)]], [[Linear Systems of ODEs]]
