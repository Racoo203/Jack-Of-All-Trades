---
title: "Partial Order"
domain: "Mathematical Foundations"
course: "Set Theory"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 2, Relaciones de Orden"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B deck Sem4_c1 (Relacion de conjuntos)"
tags: [computational-mathematics, set-theory, relations]
---
## Definition
A relation $\preceq$ on $A$ is a **partial order** if it is reflexive, antisymmetric and transitive ([[Binary Relation]]). Two elements are **comparable** if $x\preceq y$ or $y\preceq x$. If all are, the order is **total**.

- $\le$ on $\mathbb R$ is total.
- $\subseteq$ on $\mathcal P(X)$ is partial: $\{1\}$ and $\{2\}$ are not comparable.
- "Divides" on the positive integers is partial.

The **strict** version, $x\prec y$ if $x\preceq y$ and $x\ne y$, is transitive and never relates an element to itself.

<!-- ADDED: canonical, not in source notes (from here to the end of Properties) -->
**Extreme elements.** $m$ is **maximal** if nothing is above it, and it is the **maximum** if it is above everything. The maximum, if it exists, is unique and maximal. There can be several maximal elements and no maximum.

## Properties
### "Divides" is a partial order
On the positive integers: $a\mid a$. If $a\mid b$ and $b\mid a$, then $a\le b\le a$. If $b=ka$ and $c=lb$, then $c=(lk)a$. $\blacksquare$ On all the integers it fails, since $2\mid-2$ and $-2\mid2$.

### A finite order has a minimal element
*Proof.* Start from any element. If it is not minimal, move to one strictly below, and repeat. No element is repeated: returning to one would give $x\prec x$ by transitivity. As there are finitely many, it ends. $\blacksquare$

### Topological order
Every finite partial order can be extended to a total one: take a minimal element, put it first, remove it, and repeat. This is how the tasks of a project or a pipeline are ordered ([[Machine Learning Pipelines]]). The extension is not unique, unless the order was already total.

### Hasse diagram
A drawing with the greater elements above and lines only between consecutive ones. Reflexivity and what follows from transitivity are omitted.

## Examples
**Divisors of 12** with "divides":
```
      12
     /  \
    4    6
    |  / |
    2    3
     \  /
      1
```
Minimum 1, maximum 12. 4 and 6 are not comparable. Without 12, the maximal elements would be 4 and 6, and there would be no maximum. Two topological orders are $1,2,3,4,6,12$ and $1,3,2,6,4,12$.

**Dominance.** For points of the plane, $(a,b)\preceq(c,d)$ if $a\le c$ and $b\le d$. When two objectives are maximised, the maximal elements are the efficient (Pareto) solutions, and there are usually many.

## See also
[[Binary Relation]], [[Equivalence Relation]], [[Set]], [[Machine Learning Pipelines]], [[Efficient frontier]], [[First-order stochastic dominance]]
