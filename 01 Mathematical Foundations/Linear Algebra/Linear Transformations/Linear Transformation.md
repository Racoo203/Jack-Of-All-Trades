---
title: "Linear Transformation"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Linear Transformations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 4.1–4.2, 4.5"
tags: [linear-algebra, linear-maps]
---
## Definition
A function $T:V\to W$ between [[Vector Space|vector spaces]] is a **linear transformation** if for all $u,v\in V$ and scalars $c$:
$$T(u+v)=T(u)+T(v),\qquad T(cv)=cT(v)$$
(equivalently $T(au+bv)=aT(u)+bT(v)$).

**Matrix representation.** For $T:\mathbb{R}^n\to\mathbb{R}^m$ the **standard matrix** is
$$[T]=\big[\,T(e_1)\ \ T(e_2)\ \cdots\ T(e_n)\,\big]\in M_{m\times n},\qquad T(x)=[T]\,x .$$
More generally, with bases $B$ of $V$ and $C$ of $W$, $[T]_{C\leftarrow B}$ has columns $[T(b_j)]_C$ and $[T(v)]_C=[T]_{C\leftarrow B}[v]_B$.

## Properties
### A linear map is determined by a basis
$T(\mathbf 0)=\mathbf 0$ (take $c=0$), and $T(\sum c_ib_i)=\sum c_iT(b_i)$. So the images of a [[Basis and Dimension|basis]] fix $T$ completely; conversely any choice of images for a basis extends to a unique linear map. This is why every linear map $\mathbb{R}^n\to\mathbb{R}^m$ is multiplication by a matrix: write $x=\sum x_ie_i$, then $T(x)=\sum x_iT(e_i)=[T]x$.

### Composition is matrix multiplication
$[S\circ T]=[S][T]$, because $(S\circ T)(x)=S([T]x)=[S][T]x$. This is the reason matrix multiplication is defined the way it is, and why it is associative but not commutative.

### Change of basis (similarity)
If $P$ is the change-of-basis matrix from $B$ to the standard basis, then $[T]_B=P^{-1}[T]P$. Matrices related this way are **similar**; they represent the same map and share determinant, trace, rank and eigenvalues. [[Diagonalization]] is choosing $B$ so that $[T]_B$ is diagonal.

### Geometric examples in $\mathbb{R}^2$
| Map | Matrix |
|---|---|
| rotation by $\theta$ | $\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix}$ |
| reflection in the $x$-axis | $\begin{pmatrix}1&0\\0&-1\end{pmatrix}$ |
| scaling | $\begin{pmatrix}a&0\\0&b\end{pmatrix}$ |
| horizontal shear | $\begin{pmatrix}1&k\\0&1\end{pmatrix}$ |
| projection onto the line spanned by unit $u$ | $uu^T$ |

Linear maps send lines to lines (or points) and parallelograms to parallelograms; the area scales by $\lvert\det[T]\rvert$ (see [[Determinant]]).

### Non-examples
Translations $x\mapsto x+b$ ($b\neq\mathbf 0$) are affine, not linear ($T(\mathbf 0)\neq\mathbf 0$). $x\mapsto x^2$ and $x\mapsto\lVert x\rVert$ fail additivity.

### Examples beyond $\mathbb{R}^n$
Differentiation $D:P_n\to P_{n-1}$, integration $f\mapsto\int_a^xf$, transposition $A\mapsto A^T$, and the trace $M_{n\times n}\to\mathbb{R}$ are linear. The [[Laplace Transform]] is a linear map on a function space.

## Examples
$T:\mathbb{R}^3\to\mathbb{R}^2$, $T(x,y,z)=(x+2y+3z,\ 2x+4y+6z)$. Then $T(e_1)=(1,2)$, $T(e_2)=(2,4)$, $T(e_3)=(3,6)$, so
$$[T]=\begin{pmatrix}1&2&3\\2&4&6\end{pmatrix}.$$
Its [[Kernel and Image]] are computed in that note.

The derivative on $P_2$ with basis $\{1,x,x^2\}$: $D(1)=0$, $D(x)=1$, $D(x^2)=2x$, so $[D]=\begin{pmatrix}0&1&0\\0&0&2\\0&0&0\end{pmatrix}$ (as a map $P_2\to P_2$).

## See also
[[Kernel and Image]], [[Rank-Nullity Theorem]], [[Determinant]], [[Invertible Matrix Theorem]], [[Eigenvalues and Eigenvectors]], [[Diagonalization]], [[State-Space Representation]]
