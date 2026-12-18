---
title: "Linear Systems of ODEs"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "MA1002B"
course_name: "Modeling Systems with Differential Equations"
course_unit: "Módulo 1 - Sistemas de ecuaciones diferenciales lineales"
unit: "Systems of Linear Equations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1002B ma1002b-11 Sistemas de ED de primer orden; conceptos (+ ejemplos ma1002b-11ej); Zill & Cullen §8.1"
tags: [differential-equations, systems-of-odes, linear-odes]
---
## Definition
A **system of first-order ODEs in normal form** is $x_i'=g_i(t,x_1,\dots,x_n)$, $i=1,\dots,n$. It is **linear** when
$$x_i'=a_{i1}(t)x_1+\dots+a_{in}(t)x_n+f_i(t),$$
i.e. in matrix form
$$\mathbf x'=A(t)\,\mathbf x+\mathbf f(t),$$
with $\mathbf x=(x_1,\dots,x_n)^T$. It is **homogeneous** if $\mathbf f\equiv\mathbf 0$; $\mathbf x'=A\mathbf x$ is the homogeneous system associated with the nonhomogeneous one. A **solution vector** on $I$ is a differentiable $\mathbf x(t)$ satisfying the system on $I$; for $n=2$ its graph $(x_1(t),x_2(t))$ is a trajectory in the **phase plane** (state space). An **IVP** adds $\mathbf x(t_0)=\mathbf x_0$.

## Properties
### Existence
If the entries of $A(t)$ and $\mathbf f(t)$ are continuous on $I$, every IVP has a unique solution on all of $I$ ([[Existence and Uniqueness Theorem (ODE)]]).

### Superposition
Any linear combination $c_1\mathbf x_1+\dots+c_k\mathbf x_k$ of solutions of $\mathbf x'=A\mathbf x$ is a solution (the map $\mathbf x\mapsto\mathbf x'-A\mathbf x$ is linear).

### Wronskian and fundamental sets
Solutions $\mathbf x_1,\dots,\mathbf x_n$ of the homogeneous system are linearly independent on $I$ iff
$$W(\mathbf x_1,\dots,\mathbf x_n)=\det\big[\mathbf x_1\ \cdots\ \mathbf x_n\big]\neq0\quad\text{for every }t\in I.$$
(For solutions, $W$ is either never zero or identically zero, by uniqueness: if $W(t_0)=0$ a nontrivial combination vanishes at $t_0$, hence everywhere.) $n$ independent solutions form a **fundamental set**; the matrix $\Phi(t)=[\mathbf x_1\cdots\mathbf x_n]$ is a **fundamental matrix**, and it satisfies $\Phi'=A\Phi$. With continuous $A$ a fundamental set always exists, and the solution space is $n$-dimensional.

### General solution
Homogeneous: $\mathbf x_h=c_1\mathbf x_1+\dots+c_n\mathbf x_n=\Phi(t)\mathbf c$; every IVP is matched by $\mathbf c=\Phi(t_0)^{-1}\mathbf x_0$. Nonhomogeneous: $\mathbf x=\mathbf x_h+\mathbf x_p$, since the difference of two solutions solves the homogeneous system. $\mathbf x_p$ comes from undetermined coefficients ([[Method of Undetermined Coefficients]]) or [[Variation of Parameters]].

### Higher-order equations are systems
$y''+ay'+by=g$ becomes $\mathbf x'=\begin{pmatrix}0&1\\-b&-a\end{pmatrix}\mathbf x+\begin{pmatrix}0\\g\end{pmatrix}$ with $\mathbf x=(y,y')$. Conversely, a $2\times2$ constant system can be reduced to one second-order equation by elimination. The scalar Wronskian is the system Wronskian of the companion form.

### Solution methods
Constant $A$: [[Eigenvalue Method for Linear Systems]] or the [[Matrix Exponential]] $e^{At}$; the [[Laplace Transform]] (Module 2) turns the system into linear algebra in $s$. The same structure is the [[State-Space Representation]] of control theory.

## Examples
Two connected tanks ([[Mixing Problems]]) or a two-loop circuit give $\mathbf x'=A\mathbf x+\mathbf f$ with constant $A$. For $\mathbf x'=\begin{pmatrix}1&3\\5&3\end{pmatrix}\mathbf x$, the vectors $\mathbf x_1=\begin{pmatrix}1\\-1\end{pmatrix}e^{-2t}$ and $\mathbf x_2=\begin{pmatrix}3\\5\end{pmatrix}e^{6t}$ are solutions with $W=8e^{4t}\neq0$, so $\mathbf x=c_1\mathbf x_1+c_2\mathbf x_2$ is the general solution.

## See also
[[Eigenvalue Method for Linear Systems]], [[Matrix Exponential]], [[Variation of Parameters]], [[Linear Ordinary Differential Equation]], [[Phase Plane]], [[State-Space Representation]], [[Linear Independence]]
