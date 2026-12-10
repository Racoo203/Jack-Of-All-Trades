---
title: "Diagonalization"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Eigen Theory"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 3.2–3.3; MA1036 Actividad 3 (VVP: sistemas de ED)"
tags: [linear-algebra, eigen-theory, differential-equations]
---
## Definition
$A\in M_{n\times n}$ is **diagonalizable** if there exist an invertible $P$ and a diagonal $D$ with
$$A=PDP^{-1}\qquad(\text{equivalently }P^{-1}AP=D).$$
Then the columns of $P$ are [[Eigenvalues and Eigenvectors|eigenvectors]] of $A$ and the diagonal entries of $D$ the corresponding eigenvalues, in the same order. In the language of [[Linear Transformation|linear maps]]: there is a basis of eigenvectors, and in that basis the map just scales each coordinate.

## Properties
### Criterion
$A$ is diagonalizable $\iff$ $A$ has $n$ linearly independent eigenvectors $\iff$ for every eigenvalue, geometric multiplicity = algebraic multiplicity (and the characteristic polynomial splits over the field).
*Proof of the first equivalence.* $AP=PD$ column by column reads $Ap_j=d_jp_j$. So $A=PDP^{-1}$ with $P$ invertible iff the columns $p_j$ are eigenvectors that form a [[Basis and Dimension|basis]] ([[Invertible Matrix Theorem]]).
Sufficient condition: $n$ distinct eigenvalues (eigenvectors for distinct eigenvalues are independent). Real symmetric matrices are always diagonalizable, even orthogonally ([[Spectral Theorem]]).

### Non-diagonalizable example
$A=\begin{pmatrix}1&1\\0&1\end{pmatrix}$ (a shear): $\lambda=1$ with algebraic multiplicity 2 but $E_1=\operatorname{span}\{(1,0)\}$ has dimension 1. Such matrices need the Jordan form instead.

### Powers and functions of a matrix
$A^k=PD^kP^{-1}$, with $D^k=\operatorname{diag}(\lambda_i^k)$, because the inner $P^{-1}P$ factors cancel. Likewise $e^{At}=Pe^{Dt}P^{-1}$ with $e^{Dt}=\operatorname{diag}(e^{\lambda_it})$. This gives long-run behaviour of discrete systems $x_{k+1}=Ax_k$ (e.g. Markov chains: see [[Spectral Decomposition of a Transition Matrix]]) and solutions of continuous ones.

### Solving linear systems of ODEs $x'=Ax$
Substitute $x=Py$: $Py'=APy\Rightarrow y'=P^{-1}APy=Dy$, i.e. $n$ decoupled scalar equations $y_i'=\lambda_iy_i$, so $y_i=c_ie^{\lambda_it}$. Back-substituting,
$$x(t)=c_1e^{\lambda_1t}v_1+\cdots+c_ne^{\lambda_nt}v_n,$$
with the $c_i$ fixed by $x(0)=Pc$. The signs of the (real parts of the) eigenvalues give the qualitative behaviour: all negative $\Rightarrow$ decay to $\mathbf 0$; a zero eigenvalue $\Rightarrow$ a line of equilibria; a positive one $\Rightarrow$ growth along its eigenvector. The same eigenvalues are the poles in [[State-Space Representation|state-space]] control models.

## Examples
The course's Activity 3 (a two-species competition model, paraphrased): $x_1'=-2x_1+4x_2$, $x_2'=x_1-2x_2$, with $x_1(0)=100$, $x_2(0)=300$.
- $A=\begin{pmatrix}-2&4\\1&-2\end{pmatrix}$, $\operatorname{tr}A=-4$, $\det A=0$, so $\lambda^2+4\lambda=0$: $\lambda_1=0$, $\lambda_2=-4$.
- $\lambda_1=0$: $A v=\mathbf 0\Rightarrow v_1=(2,1)$. $\lambda_2=-4$: $(A+4I)v=\begin{pmatrix}2&4\\1&2\end{pmatrix}v=\mathbf 0\Rightarrow v_2=(-2,1)$.
- $x(0)=c_1(2,1)+c_2(-2,1)=(100,300)$: $c_1+c_2=300$, $2c_1-2c_2=100$, so $c_1=175$, $c_2=125$.
$$x_1(t)=350-250e^{-4t},\qquad x_2(t)=175+125e^{-4t}.$$
Check: $x_1'=1000e^{-4t}$ and $-2x_1+4x_2=-700+500e^{-4t}+700+500e^{-4t}=1000e^{-4t}$ ✓. Both populations settle on the equilibrium $(350,175)$, a point of the zero-eigenvalue line $\operatorname{span}\{(2,1)\}$; the total $x_1+2x_2$ is conserved ($=700$).

## See also
[[Eigenvalues and Eigenvectors]], [[Spectral Theorem]], [[Linear Transformation]], [[Spectral Decomposition of a Transition Matrix]], [[State-Space Representation]], [[Invertible Matrix Theorem]]
