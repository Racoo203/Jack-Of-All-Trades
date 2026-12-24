---
title: "Matrix Operations"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 3, Matrices"
unit: "Linear Systems"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B deck M3-01 (Datos y matrices)"
tags: [computational-mathematics, linear-algebra, matrices]
---
## Definition
An $m\times n$ **matrix** $A=(a_{ij})$ is a table of numbers with $m$ rows and $n$ columns.

| Operation | Requires | Definition |
|---|---|---|
| Sum | same size | $(A+B)_{ij}=a_{ij}+b_{ij}$ |
| By a scalar | nothing | $(cA)_{ij}=c\,a_{ij}$ |
| Product | columns of $A$ = rows of $B$ | $(AB)_{ij}=\sum_ka_{ik}b_{kj}$ |
| Transpose | nothing | $(A^T)_{ij}=a_{ji}$ |
| Inverse | square, $\det A\neq0$ | $AA^{-1}=A^{-1}A=I$ |

$I$ is the **identity**. Special types: **diagonal**, **upper triangular** ($a_{ij}=0$ if $i>j$), **lower triangular**, **symmetric** ($A=A^T$).

## Properties
### The product is composition
$A(Bx)=(AB)x$. This is why the product is defined that way: if $y=Bx$, then $(Ay)_i=\sum_ka_{ik}\sum_jb_{kj}x_j=\sum_j\big(\sum_ka_{ik}b_{kj}\big)x_j$. From here it follows that the product is **associative**, like the composition of functions ([[Linear Transformation]]).

### Three ways to see $AB$
- Entry $(i,j)$: row $i$ of $A$ by column $j$ of $B$ ([[Dot Product]]).
- Column $j$: $A$ by column $j$ of $B$, a combination of the columns of $A$.
- Sum of columns by rows, $\sum_k a_{\cdot k}\,b_{k\cdot}$, each of rank at most 1.

### What fails with respect to numbers
- $AB\ne BA$ in general, and one may exist without the other.
- $AB=0$ does not imply $A=0$ or $B=0$.
- $AB=AC$ does not imply $B=C$, unless $A$ is invertible.
- $(A+B)^2=A^2+AB+BA+B^2$.

### Transpose and inverse of a product
$(AB)^T=B^TA^T$, since both have entry $\sum_ka_{jk}b_{ki}$ at $(i,j)$. $(AB)^{-1}=B^{-1}A^{-1}$, since $ABB^{-1}A^{-1}=I$. The order is reversed in both.

### The inverse
It is **unique**: if $BA=I$ and $AC=I$, then $B=B(AC)=(BA)C=C$. For $2\times2$:
$$
\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\frac1{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}.
$$
For larger ones it is found with [[Gaussian Elimination]] on $[A\mid I]$. The conditions for it to exist are in [[Invertible Matrix Theorem]].

### Cost
The usual product of $n\times n$ matrices makes $n^3$ multiplications, and a matrix by a vector $n^2$. The order matters: $(AB)x$ costs $n^3+n^2$ and $A(Bx)$ only $2n^2$.

## Examples
$$
\begin{pmatrix}1&2\\0&1\end{pmatrix}\begin{pmatrix}0&1\\1&0\end{pmatrix}=\begin{pmatrix}2&1\\1&0\end{pmatrix},\qquad
\begin{pmatrix}0&1\\1&0\end{pmatrix}\begin{pmatrix}1&2\\0&1\end{pmatrix}=\begin{pmatrix}0&1\\1&2\end{pmatrix}.
$$

**Product zero with no factor zero**: $\begin{pmatrix}1&1\\1&1\end{pmatrix}\begin{pmatrix}1&1\\-1&-1\end{pmatrix}=\begin{pmatrix}0&0\\0&0\end{pmatrix}$.

**Inverse** (course): $\begin{pmatrix}2&1\\5&3\end{pmatrix}^{-1}=\begin{pmatrix}3&-1\\-5&2\end{pmatrix}$, with determinant $6-5=1$.

## See also
[[System of Linear Equations]], [[Determinant]], [[Invertible Matrix Theorem]], [[Gaussian Elimination]], [[Linear Transformation]], [[Matrix Algebra Foundations for Multivariate Analysis]]
