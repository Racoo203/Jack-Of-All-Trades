---
title: "Equivalence Relation"
domain: "Mathematical Foundations"
course: "Set Theory"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 2, Relaciones y clases de equivalencia"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B deck Sem4_c1 (Relacion de conjuntos)"
tags: [computational-mathematics, set-theory, relations]
---
## Definition
A relation $\sim$ on $A$ is an **equivalence relation** if it is reflexive, symmetric and transitive ([[Binary Relation]]). The **class** of $a$ is
$$
[a]=\{x\in A\mid x\sim a\},
$$
and the **quotient set** $A/{\sim}$ is the set of all the classes.

A **partition** of $A$ is a collection of subsets $A_i$ that are non-empty, disjoint two by two, and whose union is $A$.

## Properties
### Two classes are equal or disjoint
If $[a]\cap[b]\neq\varnothing$, then $[a]=[b]$.
*Proof.* Let $c\sim a$ and $c\sim b$. By symmetry and transitivity $a\sim b$. If $x\sim a$, then $x\sim b$, so $[a]\subseteq[b]$. The other inclusion is the same with the letters exchanged. $\blacksquare$

### Equivalences and partitions are the same thing
1. The classes of an equivalence relation form a partition: each $a\in[a]$, so they are not empty and cover $A$, and by the previous result they are disjoint or equal.
2. Given a partition, "$x\sim y$ if they are in the same part" is reflexive (each $x$ is in some part), symmetric, and transitive (each $y$ is in only one part). Its classes are the parts. $\blacksquare$

### Well-defined operations
To define something on the classes using a representative, the result must not depend on which one is chosen. $[a]+[b]=[a+b]$ works for congruence modulo $n$ ([[Congruence Relation]]). "The numerator of the fraction" does not work for rational numbers, because $\tfrac12=\tfrac24$.

### Any function gives one
<!-- ADDED: canonical, not in source notes -->
For $f:A\to B$, "$x\sim y$ if $f(x)=f(y)$" is an equivalence relation, and its classes are the preimages $f^{-1}(\{b\})$ that are not empty.

### Equivalences that are already in the vault
Congruence modulo $n$, [[Logical Equivalence]], homotopy ([[Homotopy and Homotopy Equivalence]]), and communication between states of a Markov chain ([[Irreducible Class]]).

## Examples
**Is it a partition of $A=\{4,2,\{5,1\},3\}$?**
- $\{\{4\},\{2\},\{\{5,1\}\},\{3\}\}$: yes. The union returns the four elements.
- $\{\{\{4,2\}\},\{5,1\},\{3\}\}$: no. The union is $\{\{4,2\},5,1,3\}$, which is another set.

**Count.** The equivalence relations on 3 elements are as many as the partitions: one with a single part, three of the form 2+1, and one with three parts. Total 5 (Bell number $B_3$).

**Near miss.** "$\lvert x-y\rvert\le1$" on $\mathbb Z$ is reflexive and symmetric, but not transitive: $0\sim1\sim2$ and $0\not\sim2$. "Being similar" is usually not an equivalence.

## See also
[[Binary Relation]], [[Partial Order]], [[Congruence Relation]], [[Quotient Space]], [[Irreducible Class]], [[Function]]
