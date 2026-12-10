---
title: "Vector Space"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Vector Spaces"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 1.1"
tags: [linear-algebra, vector-spaces]
---
## Definition
A **vector space** over a field $\mathbb{F}$ (here $\mathbb{R}$, sometimes $\mathbb{C}$) is a set $V$ with an addition $V\times V\to V$ and a scalar multiplication $\mathbb{F}\times V\to V$ such that for all $u,v,w\in V$ and $a,b\in\mathbb{F}$:

1. $u+v\in V$ (closure under addition)
2. $u+v=v+u$
3. $(u+v)+w=u+(v+w)$
4. there is $\mathbf 0\in V$ with $v+\mathbf 0=v$
5. for each $v$ there is $-v$ with $v+(-v)=\mathbf 0$
6. $av\in V$ (closure under scalar multiplication)
7. $a(u+v)=au+av$
8. $(a+b)v=av+bv$
9. $a(bv)=(ab)v$
10. $1v=v$

Elements of $V$ are called vectors regardless of what they are (tuples, polynomials, matrices, functions).

## Properties
### Basic consequences of the axioms
For every $v\in V$ and scalar $a$: (i) $0v=\mathbf 0$; (ii) $a\mathbf 0=\mathbf 0$; (iii) $(-1)v=-v$; (iv) if $av=\mathbf 0$ then $a=0$ or $v=\mathbf 0$.

*Proof of (i).* $0v=(0+0)v=0v+0v$ by axiom 8; add $-(0v)$ to both sides to get $\mathbf 0=0v$.
*Proof of (iii).* $v+(-1)v=1v+(-1)v=(1-1)v=0v=\mathbf 0$, so $(-1)v$ is the additive inverse of $v$, which is unique (if $v+x=v+y=\mathbf 0$ then $x=x+(v+y)=(x+v)+y=y$).
*Proof of (iv).* If $a\neq0$, then $v=a^{-1}(av)=a^{-1}\mathbf 0=\mathbf 0$ by (ii).

### Standard examples
- $\mathbb{R}^n$ with componentwise operations — the course's main setting (syllabus Tema 1 is titled "Espacios vectoriales ($\mathbb{R}^n$)").
- $P_n$: real polynomials of degree $\le n$; $\dim P_n=n+1$.
- $M_{m\times n}$: real $m\times n$ matrices; $\dim=mn$.
- $C[a,b]$: continuous functions on $[a,b]$ (infinite-dimensional); the home of [[Orthogonal Polynomials]].
- Solution set of a homogeneous system $A\mathbf x=\mathbf 0$ (a [[Subspace]] of $\mathbb{R}^n$).

### Non-examples
- $\{(x,y):y=x+1\}\subset\mathbb{R}^2$: does not contain $\mathbf 0$.
- $\{(x,y):x,y\ge0\}$: not closed under multiplication by $-1$.
- Polynomials of degree **exactly** $n$: the sum $x^n+(-x^n)=0$ leaves the set.

## Examples
Is $V=\{(x,y,z)\in\mathbb{R}^3: x-2y+z=0\}$ a vector space under the usual operations? It is a [[Subspace]] of $\mathbb{R}^3$: $\mathbf 0\in V$; if $u,v\in V$ then $(u_1+v_1)-2(u_2+v_2)+(u_3+v_3)=0+0=0$; and $a u_1-2au_2+au_3=a\cdot0=0$. The remaining axioms are inherited from $\mathbb{R}^3$. Geometrically it is a plane through the origin, $\dim V=2$.

## See also
[[Subspace]], [[Linear Combination and Span]], [[Basis and Dimension]], [[Inner Product Space]], [[Linear Transformation]], [[Metric Space]]
