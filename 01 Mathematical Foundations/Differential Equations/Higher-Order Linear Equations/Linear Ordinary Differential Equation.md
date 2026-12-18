---
title: "Linear Ordinary Differential Equation"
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
source_ref: "F1010 S3_A1 Masa resorte (sistema fundamental), S2_A2 Teoría de las EDL; Zill & Cullen §4.1"
tags: [differential-equations, linear-odes]
---
## Definition
An $n$-th order **linear ODE** has the form
$$a_n(x)y^{(n)}+a_{n-1}(x)y^{(n-1)}+\dots+a_1(x)y'+a_0(x)y=g(x),$$
written $L[y]=g$ with the linear operator $L=a_nD^n+\dots+a_1D+a_0$. It is **homogeneous** if $g\equiv0$. On an interval $I$ where the $a_k,g$ are continuous and $a_n\neq0$ (divide to get the normal form), every IVP has a unique solution on all of $I$ ([[Existence and Uniqueness Theorem (ODE)]]).

## Properties
### Superposition
$L$ is linear: $L[c_1y_1+c_2y_2]=c_1L[y_1]+c_2L[y_2]$. Hence any linear combination of solutions of $L[y]=0$ is a solution, and if $L[y_{p,i}]=g_i$ then $L[\sum y_{p,i}]=\sum g_i$.

### Linear independence and the Wronskian
Functions $y_1,\dots,y_n$ are linearly independent on $I$ if $\sum c_ky_k\equiv0$ forces all $c_k=0$. Their **Wronskian** is
$$W(y_1,\dots,y_n)=\det\begin{pmatrix}y_1&\cdots&y_n\\ y_1'&\cdots&y_n'\\ \vdots&&\vdots\\ y_1^{(n-1)}&\cdots&y_n^{(n-1)}\end{pmatrix}.$$
If $W(x_0)\neq0$ at one point, the functions are independent (a dependence relation and its derivatives would give a nontrivial kernel of that matrix). For **solutions** of $L[y]=0$ the converse holds and more: $W$ is either identically zero or never zero on $I$, by **Abel's formula** for $n=2$, $W(x)=W(x_0)\exp\!\left(-\int_{x_0}^x\frac{a_1}{a_2}\right)$.
For two functions the course uses the quick test "$y_1/y_2$ is not constant".

### Fundamental set and general solution
The solutions of $L[y]=0$ form an $n$-dimensional vector space. Any $n$ independent solutions (a **fundamental set**) are a basis, so the general homogeneous solution is $y_h=c_1y_1+\dots+c_ny_n$.
*Why dimension $n$:* the map $y\mapsto(y(x_0),\dots,y^{(n-1)}(x_0))\in\mathbb R^n$ is linear, onto (existence) and one-to-one (uniqueness), hence an isomorphism (see [[Basis and Dimension]]).

### Nonhomogeneous equation
If $y_p$ is any particular solution of $L[y]=g$, every solution is $y=y_h+y_p$: the difference of two solutions solves $L[y]=0$. Particular solutions come from the [[Method of Undetermined Coefficients]] or [[Variation of Parameters]].

## Examples
$y''-y=0$ has $y_1=e^x$, $y_2=e^{-x}$ with $W=\det\begin{pmatrix}e^x&e^{-x}\\e^x&-e^{-x}\end{pmatrix}=-2\neq0$, so $y_h=c_1e^x+c_2e^{-x}$. Since $\cosh x,\sinh x$ also form a fundamental set, $y_h=d_1\cosh x+d_2\sinh x$ describes the same family.

## See also
[[Ordinary Differential Equation]], [[Homogeneous Linear ODE with Constant Coefficients]], [[Method of Undetermined Coefficients]], [[Variation of Parameters]], [[Linear Systems of ODEs]], [[Linear Independence]], [[Laplace Transform]]
