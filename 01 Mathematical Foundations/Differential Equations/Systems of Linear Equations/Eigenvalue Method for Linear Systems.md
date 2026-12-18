---
title: "Eigenvalue Method for Linear Systems"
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
source_ref: "MA1002B ma1002b-12 SEDL homogéneo: solución (+ ejemplos ma1002b-12ej), Prerrequisitos page; Zill & Cullen §8.2"
tags: [differential-equations, systems-of-odes, eigenvalues]
---
## Definition
For $\mathbf x'=A\mathbf x$ with constant $n\times n$ matrix $A$, try $\mathbf x=\mathbf k\,e^{\lambda t}$. Then $\lambda\mathbf ke^{\lambda t}=A\mathbf ke^{\lambda t}$, so
$$A\mathbf k=\lambda\mathbf k:$$
$\lambda$ must be an eigenvalue and $\mathbf k$ an associated eigenvector ([[Eigenvalues and Eigenvectors]]). Three cases build a fundamental set.

**1. Diagonalizable $A$ (real eigenvalues, a basis of eigenvectors).** $\mathbf x=c_1\mathbf k_1e^{\lambda_1t}+\dots+c_n\mathbf k_ne^{\lambda_nt}$.

**2. Deficient eigenvalue** (geometric multiplicity < algebraic multiplicity). With one eigenvector $\mathbf k$ for $\lambda$:
$$\mathbf x_1=\mathbf ke^{\lambda t},\quad\mathbf x_2=\mathbf k\,te^{\lambda t}+\mathbf p\,e^{\lambda t},\quad\mathbf x_3=\mathbf k\frac{t^2}{2}e^{\lambda t}+\mathbf p\,te^{\lambda t}+\mathbf q\,e^{\lambda t},$$
where $(A-\lambda I)\mathbf k=\mathbf 0$, $(A-\lambda I)\mathbf p=\mathbf k$, $(A-\lambda I)\mathbf q=\mathbf p$ (a chain of **generalized eigenvectors**).

**3. Complex pair** $\lambda=\alpha\pm\beta i$ with eigenvector $\mathbf k=\mathbf b_1+i\,\mathbf b_2$ for $\alpha+\beta i$:
$$\mathbf x_1=(\mathbf b_1\cos\beta t-\mathbf b_2\sin\beta t)e^{\alpha t},\qquad\mathbf x_2=(\mathbf b_2\cos\beta t+\mathbf b_1\sin\beta t)e^{\alpha t}.$$

## Properties
### Independence in case 1
$W(t)=\det[\mathbf k_1e^{\lambda_1t}\cdots\mathbf k_ne^{\lambda_nt}]=e^{(\sum\lambda_i)t}\det[\mathbf k_1\cdots\mathbf k_n]\neq0$, because eigenvectors forming a basis give an invertible matrix and the exponential never vanishes. Recall $A$ is diagonalizable over $\mathbb R$ iff all eigenvalues are real and each has equal geometric and algebraic multiplicity (the course calls such an eigenvalue **complete**, otherwise **deficient**; see [[Diagonalization]]).

### Derivation of case 2
Substitute $\mathbf x_2=\mathbf kte^{\lambda t}+\mathbf pe^{\lambda t}$: $\mathbf x_2'=\mathbf ke^{\lambda t}+\lambda\mathbf kte^{\lambda t}+\lambda\mathbf pe^{\lambda t}$. Setting $\mathbf x_2'=A\mathbf x_2$ and grouping,
$$(A\mathbf k-\lambda\mathbf k)\,te^{\lambda t}+(A\mathbf p-\lambda\mathbf p-\mathbf k)\,e^{\lambda t}=\mathbf 0,$$
so $(A-\lambda I)\mathbf k=\mathbf 0$ (true) and $(A-\lambda I)\mathbf p=\mathbf k$. The third solution is the same computation one level up. A $\mathbf p$ always exists for a deficient eigenvalue ($\mathbf k$ can be chosen in the range of $A-\lambda I$; Jordan form).

### Derivation of case 3
$\mathbf ke^{(\alpha+\beta i)t}=(\mathbf b_1+i\mathbf b_2)e^{\alpha t}(\cos\beta t+i\sin\beta t)$ is a complex solution; since $A$ is real, its real and imaginary parts are real solutions, and they are $\mathbf x_1,\mathbf x_2$. The conjugate eigenvalue gives nothing new.

<!-- ADDED: canonical, not in course sources -->
### Long-run behaviour
Every solution is a combination of $t^je^{\lambda t}$ terms, so $\mathbf x(t)\to\mathbf 0$ for every initial condition iff every eigenvalue has negative real part. This is the basis of [[Stability of Critical Points]] and the [[Trace-Determinant Plane]].

## Examples
- $A=\begin{pmatrix}1&3\\5&3\end{pmatrix}$: $\lambda=-2,6$, $\mathbf k_1=(1,-1)^T$, $\mathbf k_2=(3,5)^T$; $\mathbf x=c_1(1,-1)^Te^{-2t}+c_2(3,5)^Te^{6t}$ (a saddle).
- $A=\begin{pmatrix}3&-18\\2&-9\end{pmatrix}$: $\lambda=-3$ double with only $\mathbf k=(3,1)^T$. Solve $(A+3I)\mathbf p=\mathbf k$: $6p_1-18p_2=3$, e.g. $\mathbf p=(\tfrac12,0)^T$. So $\mathbf x=c_1(3,1)^Te^{-3t}+c_2\left[(3,1)^Tte^{-3t}+(\tfrac12,0)^Te^{-3t}\right]$.
- $A=\begin{pmatrix}6&-1\\5&4\end{pmatrix}$: $\lambda=5\pm2i$; for $5+2i$, $\mathbf k=(1,1-2i)^T$, so $\mathbf b_1=(1,1)^T$, $\mathbf b_2=(0,-2)^T$ and
$\mathbf x_1=(\cos2t,\ \cos2t+2\sin2t)^Te^{5t}$, $\mathbf x_2=(\sin2t,\ \sin2t-2\cos2t)^Te^{5t}$ (an unstable spiral).

## See also
[[Linear Systems of ODEs]], [[Eigenvalues and Eigenvectors]], [[Diagonalization]], [[Matrix Exponential]], [[Trace-Determinant Plane]], [[Homogeneous Linear ODE with Constant Coefficients]]
