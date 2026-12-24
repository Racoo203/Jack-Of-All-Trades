---
title: "Binary Relation"
domain: "Mathematical Foundations"
course: "Set Theory"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 2, Definicion de Relacion"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B deck Sem4_c1 (Relacion de conjuntos); Epp, Discrete Mathematics with Applications (4th ed.)"
tags: [computational-mathematics, set-theory, relations]
---
## Definition
A **binary relation** from $A$ to $B$ is a subset $R\subseteq A\times B$. $x\,R\,y$ means $(x,y)\in R$. If $A=B$, it is a relation *on* $A$.

It can be shown as a set of pairs, an arrow diagram, a directed graph (if $A=B$), or the **matrix** $M$ with $M_{xy}=1$ if $x\,R\,y$ and $0$ otherwise ([[Graph Codifying]]).

## Properties
### Four properties of a relation on $A$
| Property | Condition, for all $x,y,z\in A$ | In the matrix |
|---|---|---|
| **Reflexive** | $x\,R\,x$ | ones on the diagonal |
| **Symmetric** | $x\,R\,y\to y\,R\,x$ | $M=M^T$ |
| **Antisymmetric** | $x\,R\,y\land y\,R\,x\to x=y$ | no pair of ones facing each other outside the diagonal |
| **Transitive** | $x\,R\,y\land y\,R\,z\to x\,R\,z$ | where $M^2$ is positive, $M$ has a one |

For the last, $(M^2)_{xz}=\sum_yM_{xy}M_{yz}$ counts the intermediate elements $y$.

Reflexive + symmetric + transitive is an [[Equivalence Relation]]. Reflexive + antisymmetric + transitive is a [[Partial Order]].

### Antisymmetric is not "not symmetric"
Equality is both. The relation $\{(1,2),(2,1),(1,3)\}$ is neither.

### A condition without cases is true
The four are statements "for all… if… then". If nothing satisfies the hypothesis, the property **holds**. For example, $R=\{(1,2),(3,2)\}$ is transitive, because there is no chain $x\,R\,y\,R\,z$ to check.

> [!warning] Course deck
> The slide on transitivity rejects a diagram "because none goes to a third". Not having chains does not break transitivity. It breaks only if there is a chain $x\,R\,y\,R\,z$ *without* the arrow $x\,R\,z$.

### Inverse and composition
<!-- ADDED: canonical, not in source notes -->
$R^{-1}=\{(y,x)\mid x\,R\,y\}$, and $S\circ R=\{(x,z)\mid\exists y:\ x\,R\,y\land y\,S\,z\}$. With them, $R$ is symmetric iff $R=R^{-1}$, and transitive iff $R\circ R\subseteq R$.

### Transitive closure
<!-- ADDED: canonical, not in source notes -->
The smallest transitive relation that contains $R$ is $R^+=R\cup R^2\cup R^3\cup\cdots$, and $x\,R^+\,y$ says that there is a path from $x$ to $y$. With $n$ elements, $n$ powers are enough, since a path without repeated intermediate vertices has at most $n$ arrows. For all pairs, **Warshall's algorithm** does it in $O(n^3)$: for each $k$, add $(i,j)$ if $(i,k)$ and $(k,j)$ are already there.

## Examples
$A=\{1,2\}$, $B=\{1,2,3\}$, $x\,R\,y$ if $x-y$ is odd: $R=\{(1,2),(2,1),(2,3)\}$.

**Ancestor of**, on {grandfather, father, son}:
$$
M=\begin{pmatrix}0&1&1\\0&0&1\\0&0&0\end{pmatrix},\qquad M^2=\begin{pmatrix}0&0&1\\0&0&0\\0&0&0\end{pmatrix}.
$$
It is transitive ($M^2$ is positive only where $M$ has a one), antisymmetric, and neither reflexive nor symmetric. So it is neither an equivalence nor a partial order. It is a *strict* order.

**Counting.** On a set with $n$ elements there are $2^{n^2}$ relations, $2^{n^2-n}$ of them reflexive (the diagonal is fixed) and $2^{n(n+1)/2}$ symmetric (the upper half decides).

## See also
[[Equivalence Relation]], [[Partial Order]], [[Function]], [[Power Set and Cartesian Product]], [[Graph Codifying]], [[Graph (Discrete Mathematics)]]
