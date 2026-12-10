---
title: "Orthogonal Projection"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Inner Product and Orthogonality"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 2.5; MA1036 Actividad Módulo II (ajuste de datos)"
tags: [linear-algebra, orthogonality, least-squares]
---
## Definition
**Onto a vector.** For $u\neq\mathbf 0$ in an [[Inner Product Space]],
$$\operatorname{proj}_u v=\frac{\langle v,u\rangle}{\langle u,u\rangle}\,u,$$
and $v-\operatorname{proj}_uv\perp u$.

**Onto a subspace.** Let $W$ be a finite-dimensional [[Subspace]] with [[Orthonormal Basis]] $u_1,\dots,u_k$. The orthogonal projection of $v$ onto $W$ is
$$\operatorname{proj}_Wv=\sum_{i=1}^k\langle v,u_i\rangle\,u_i .$$
The **orthogonal complement** is $W^\perp=\{x:\langle x,w\rangle=0\ \forall w\in W\}$.

In $\mathbb{R}^n$ with $W=\operatorname{col}(A)$ ($A$ with independent columns), the projection matrix is $P=A(A^TA)^{-1}A^T$; with orthonormal columns $Q$, $P=QQ^T$.

## Properties
### Orthogonal decomposition
Every $v$ splits uniquely as $v=\hat v+z$ with $\hat v=\operatorname{proj}_Wv\in W$ and $z=v-\hat v\in W^\perp$.
*Proof.* $\langle v-\hat v,u_j\rangle=\langle v,u_j\rangle-\sum_i\langle v,u_i\rangle\langle u_i,u_j\rangle=\langle v,u_j\rangle-\langle v,u_j\rangle=0$ for each $j$, so $z\perp W$. Uniqueness: if $\hat v+z=\hat v'+z'$ then $\hat v-\hat v'=z'-z\in W\cap W^\perp=\{\mathbf 0\}$.
Hence $V=W\oplus W^\perp$ and $\dim W+\dim W^\perp=n$ in $\mathbb{R}^n$.

### Best approximation theorem
$\hat v=\operatorname{proj}_Wv$ is the unique closest point of $W$ to $v$: $\lVert v-\hat v\rVert<\lVert v-w\rVert$ for all $w\in W$, $w\neq\hat v$.
*Proof.* $v-w=(v-\hat v)+(\hat v-w)$ where the first term is in $W^\perp$ and the second in $W$. By Pythagoras, $\lVert v-w\rVert^2=\lVert v-\hat v\rVert^2+\lVert\hat v-w\rVert^2>\lVert v-\hat v\rVert^2$.

### Least squares
An inconsistent system $Ax=b$ has no solution, but $\min_x\lVert Ax-b\rVert$ is attained when $A\hat x=\operatorname{proj}_{\operatorname{col}A}b$, i.e. when the residual $b-A\hat x\perp\operatorname{col}A$:
$$A^T(b-A\hat x)=\mathbf 0\iff A^TA\hat x=A^Tb\quad\text{(normal equations)}.$$
If $A$ has independent columns, $A^TA$ is invertible and $\hat x=(A^TA)^{-1}A^Tb$. Fitting a line $y=mx+b$ to points $(x_i,y_i)$ is this with $A=[x\ \ \mathbf 1]$; the statistical treatment is in [[Simple Linear Regression and Least Squares]] and [[Multiple Linear Regression]].

### Projection matrices
$P=A(A^TA)^{-1}A^T$ is symmetric and idempotent ($P^2=P$); $I-P$ projects onto $W^\perp$. Its eigenvalues are 0 and 1.

## Examples
The course's data-fitting activity: resistance $R$ (ohms) vs temperature $T$ (°C), five measurements $(20.2,765),(32.65,826),(52,872),(73.3,941),(95.6,1032.3)$. Solving the normal equations for $R=mT+b$ gives $m\approx3.387$ Ω/°C and $b\approx701.8$ Ω, so $R(90)\approx1006.7$ Ω. Units: $m$ in Ω/°C, $b$ in Ω.
The same activity fits an exponential $p=re^{st}$ by least squares on $z=\ln p=\ln r+st$: projection is linear in the unknowns $(\ln r,s)$, not in $(r,s)$, so log-linearising is what makes the method apply (note that it minimises error in $\ln p$, not in $p$).

## See also
[[Inner Product Space]], [[Orthonormal Basis]], [[Gram-Schmidt Process]], [[Simple Linear Regression and Least Squares]], [[Multiple Linear Regression]], [[Principal Component Analysis]]
