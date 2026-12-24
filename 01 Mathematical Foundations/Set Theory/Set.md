---
title: "Set"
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
A **set** is a collection of objects, its **elements**. $x\in A$ says that $x$ is one of them. A set is described in two ways:
- by **extension**, listing the elements: $\{2,4,6\}$;
- by **intension**, with a property: $\{x\in D\mid P(x)\}$, the elements of the domain $D$ that satisfy the predicate $P$.

Order and repetition do not matter: $\{1,2\}=\{2,1,1\}$.

**Subset.** $A\subseteq B$ if every element of $A$ is in $B$:
$$
A\subseteq B\iff\forall x\,(x\in A\to x\in B).
$$
It is **proper**, $A\subset B$, if in addition $A\ne B$. The **empty set** $\varnothing$ has no elements.

Usual sets: $\mathbb N\subset\mathbb Z\subset\mathbb Q\subset\mathbb R\subset\mathbb C$.

## Properties
### Equality is double inclusion
$A=B\iff A\subseteq B$ and $B\subseteq A$. Both sides say $\forall x\,(x\in A\leftrightarrow x\in B)$. This is the usual way to prove that two sets are equal.

### The empty set is a subset of every set, and there is only one
$\varnothing\subseteq A$ because $x\in\varnothing\to x\in A$ has a false hypothesis for every $x$, so it is true (see [[Propositional Logic]]). If $\varnothing_1$ and $\varnothing_2$ are both empty, each is contained in the other, so they are equal. $\blacksquare$

### Inclusion is transitive
If $A\subseteq B$ and $B\subseteq C$, then $x\in A$ gives $x\in B$, which gives $x\in C$. Together with $A\subseteq A$ and double inclusion, $\subseteq$ is a [[Partial Order]].

### Element is not subset
$\in$ relates an object to a set, and $\subseteq$ relates two sets. Let $A=\{\{1,2\},\{3,4\},\{5\},6\}$, which has **four** elements.

| Statement | Value | Reason |
|---|---|---|
| $\{1,2\}\in A$ | true | it is one of the four |
| $\{1,2\}\subseteq A$ | false | 1 is not an element of $A$ |
| $\{\{1,2\}\}\subseteq A$ | true | its only element is in $A$ |
| $5\in A$ | false | the element is $\{5\}$ |
| $\{6\}\subseteq A$ | true | $6\in A$ |

### Not every property defines a set
<!-- ADDED: canonical, not in source notes -->
If "the set of all sets that are not elements of themselves", $R=\{X\mid X\notin X\}$, existed, then $R\in R\iff R\notin R$, a contradiction (**Russell's paradox**). That is why intension always takes the elements from a set $D$ already known.

## Examples
$\varnothing\in\{\varnothing\}$ is true, $\varnothing\subseteq\{\varnothing\}$ is true, $\varnothing\subset\varnothing$ is false, and $0=\varnothing$ is false. The set $\{\varnothing\}$ has one element.

$\{x\in\mathbb Z\mid-2<x<5\}=\{-1,0,1,2,3,4\}$. It does not contain $1.5$, which satisfies the inequality and is not an integer.

## See also
[[Set Operations]], [[Power Set and Cartesian Product]], [[Quantifiers]], [[Partial Order]], [[Countable and Uncountable Sets]]
