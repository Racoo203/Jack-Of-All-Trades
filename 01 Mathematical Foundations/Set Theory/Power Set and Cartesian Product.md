---
title: "Power Set and Cartesian Product"
domain: "Mathematical Foundations"
course: "Set Theory"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 2, Conceptos basicos de conjuntos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B deck Sem1_c1_1 (Conjuntos)"
tags: [computational-mathematics, set-theory, sets]
---
## Definition
The **power set** of $A$ is the set of all its subsets:
$$
\mathcal P(A)=\{B\mid B\subseteq A\}.
$$
It always contains $\varnothing$ and $A$.

The **Cartesian product** of $A$ and $B$ is the set of ordered pairs
$$
A\times B=\{(a,b)\mid a\in A,\ b\in B\}.
$$
In a pair the order matters: $(a,b)=(c,d)\iff a=c$ and $b=d$. In general $A\times B\ne B\times A$.

## Properties
### Size of the power set
If $\lvert A\rvert=n$, then $\lvert\mathcal P(A)\rvert=2^n$.
*Proof.* A subset is determined by saying, for each of the $n$ elements, whether it is in or not. These are $n$ independent choices between 2 options. $\blacksquare$

That is the number of rows of a [[Truth Table]] with $n$ variables, for the same reason.

### Size of the product
If $A$ and $B$ are finite, $\lvert A\times B\rvert=\lvert A\rvert\,\lvert B\rvert$: for each $a$ there are $\lvert B\rvert$ pairs. In particular $A\times\varnothing=\varnothing$.

### The product distributes
$A\times(B\cup C)=(A\times B)\cup(A\times C)$, and the same with $\cap$. Both say $x\in A$ and ($y\in B$ or $y\in C$).

### What they are for
- A [[Binary Relation]] from $A$ to $B$ is an element of $\mathcal P(A\times B)$. If the sizes are $m$ and $n$, there are $2^{mn}$ relations.
- A table of a database is a subset of a product of domains ([[Relational Algebra]]).
- $\mathbb R^n$ is the product of $n$ copies of $\mathbb R$.

## Examples
$\mathcal P(\{4,15\})=\{\varnothing,\{4\},\{15\},\{4,15\}\}$.

$\{1,4,14\}\times\{1,3\}=\{(1,1),(1,3),(4,1),(4,3),(14,1),(14,3)\}$: $3\cdot2=6$ pairs.

$\mathcal P(\varnothing)=\{\varnothing\}$, with $2^0=1$ element, and $\mathcal P(\mathcal P(\varnothing))=\{\varnothing,\{\varnothing\}\}$.

## See also
[[Set]], [[Set Operations]], [[Binary Relation]], [[Relational Algebra]], [[Countable and Uncountable Sets]]
