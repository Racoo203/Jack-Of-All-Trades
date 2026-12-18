---
title: "Matrix Exponential"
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
source_ref: "MA1002B ma1002b-12, ma1002b-13 (fundamental matrix, variation of parameters); Zill & Cullen §8.4; canonical"
tags: [differential-equations, systems-of-odes, state-space]
---
## Definition
For a square matrix $A$,
$$e^{At}=\sum_{k=0}^{\infty}\frac{(At)^k}{k!}=I+At+\frac{A^2t^2}{2!}+\cdots$$
The series converges for every $t$ (entrywise bounded by $e^{\lVert A\rVert t}$). $\Phi(t)=e^{At}$ is the **fundamental matrix** of $\mathbf x'=A\mathbf x$ with $\Phi(0)=I$, also called the **state transition matrix** in control: the solution of $\mathbf x'=A\mathbf x$, $\mathbf x(0)=\mathbf x_0$ is
$$\mathbf x(t)=e^{At}\mathbf x_0 .$$

## Properties
### It solves the system
Differentiate the series term by term: $\frac{d}{dt}e^{At}=\sum_{k\ge1}\frac{A^kt^{k-1}}{(k-1)!}=Ae^{At}$. With $e^{A\cdot0}=I$, uniqueness ([[Existence and Uniqueness Theorem (ODE)]]) makes $e^{At}\mathbf x_0$ the solution.

<!-- ADDED: canonical, not in course sources -->
### Algebra
- $e^{A(t+s)}=e^{At}e^{As}$ and $(e^{At})^{-1}=e^{-At}$, so $e^{At}$ is always invertible.
- $e^{(A+B)t}=e^{At}e^{Bt}$ **only if** $AB=BA$.
- $\det e^{At}=e^{\operatorname{tr}(A)t}$ (Liouville), the Wronskian of the fundamental set.
- From any fundamental matrix: $e^{At}=\Phi(t)\Phi(0)^{-1}$; more generally the transition from $t_0$ to $t$ is $\Phi(t)\Phi(t_0)^{-1}$.

### How to compute it
1. **Diagonalizable** $A=PDP^{-1}$: $e^{At}=Pe^{Dt}P^{-1}$ with $e^{Dt}=\operatorname{diag}(e^{\lambda_it})$ (see [[Diagonalization]]).
2. **Nilpotent part:** if $A=\lambda I+N$ with $N^m=0$, then $e^{At}=e^{\lambda t}\left(I+Nt+\dots+\frac{N^{m-1}t^{m-1}}{(m-1)!}\right)$ (the two parts commute). This reproduces the $t\,e^{\lambda t}$ terms of deficient eigenvalues in the [[Eigenvalue Method for Linear Systems]].
3. **Laplace:** $e^{At}=\mathcal L^{-1}\{(sI-A)^{-1}\}$, because transforming $\Phi'=A\Phi$, $\Phi(0)=I$ gives $(sI-A)\hat\Phi=I$ (see [[Laplace Transform]], [[State-Space Representation]]).

### Variation-of-constants formula
For $\mathbf x'=A\mathbf x+\mathbf f(t)$, $\mathbf x(t_0)=\mathbf x_0$:
$$\mathbf x(t)=e^{A(t-t_0)}\mathbf x_0+\int_{t_0}^te^{A(t-s)}\mathbf f(s)\,ds,$$
the matrix form of [[Variation of Parameters]] with $\Phi=e^{At}$ (the integral is a convolution, cf. [[Convolution Theorem (Laplace)]]).

## Examples
- $A=\begin{pmatrix}0&1\\-1&0\end{pmatrix}$: $A^2=-I$, so the series splits into cosine and sine series and $e^{At}=\begin{pmatrix}\cos t&\sin t\\-\sin t&\cos t\end{pmatrix}$, a rotation: trajectories are circles (a centre).
- $A=\begin{pmatrix}2&1\\0&2\end{pmatrix}=2I+N$, $N^2=0$: $e^{At}=e^{2t}\begin{pmatrix}1&t\\0&1\end{pmatrix}$.

## See also
[[Linear Systems of ODEs]], [[Eigenvalue Method for Linear Systems]], [[Variation of Parameters]], [[Diagonalization]], [[Laplace Transform]], [[State-Space Representation]]
