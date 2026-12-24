---
title: "Set Operations"
domain: "Mathematical Foundations"
course: "Set Theory"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 2, Operaciones con conjuntos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B decks Sem1_c1_1 and Sem1_c1_2 (Conjuntos, Propiedades)"
tags: [computational-mathematics, set-theory, sets]
---
## Definition
For subsets $A,B$ of a universe $U$:

| Operation | Definition | Connective |
|---|---|---|
| Union | $A\cup B=\{x\mid x\in A\lor x\in B\}$ | or |
| Intersection | $A\cap B=\{x\mid x\in A\land x\in B\}$ | and |
| Difference | $A\setminus B=\{x\mid x\in A\land x\notin B\}$ | and not |
| Complement | $A^c=U\setminus A$ | not |

$A$ and $B$ are **disjoint** if $A\cap B=\varnothing$. The complement only makes sense once $U$ is fixed.

## Properties
### The laws
| Law | Union | Intersection |
|---|---|---|
| Commutative | $A\cup B=B\cup A$ | $A\cap B=B\cap A$ |
| Associative | $(A\cup B)\cup C=A\cup(B\cup C)$ | $(A\cap B)\cap C=A\cap(B\cap C)$ |
| Distributive | $A\cup(B\cap C)=(A\cup B)\cap(A\cup C)$ | $A\cap(B\cup C)=(A\cap B)\cup(A\cap C)$ |
| Identity | $A\cup\varnothing=A$ | $A\cap U=A$ |
| Complement | $A\cup A^c=U$ | $A\cap A^c=\varnothing$ |
| Idempotent | $A\cup A=A$ | $A\cap A=A$ |
| Domination | $A\cup U=U$ | $A\cap\varnothing=\varnothing$ |
| De Morgan | $(A\cup B)^c=A^c\cap B^c$ | $(A\cap B)^c=A^c\cup B^c$ |
| Absorption | $A\cup(A\cap B)=A$ | $A\cap(A\cup B)=A$ |

Also $(A^c)^c=A$ and $A\setminus B=A\cap B^c$.

### They are the laws of logic
Each law holds because the corresponding formulas on "$x\in A$", "$x\in B$" are equivalent ([[Logical Equivalence]]). For De Morgan,
$$
x\in(A\cup B)^c\iff\neg(x\in A\lor x\in B)\iff x\notin A\land x\notin B\iff x\in A^c\cap B^c.
$$
Both, sets and propositions, are examples of a [[Boolean Algebra]].

### Two ways to prove an identity
1. **Double inclusion**: take $x$ on one side and reach the other, and then the reverse.
2. **Algebra**: apply the laws. For example,
$$
(A\setminus B)\setminus C=(A\cap B^c)\cap C^c=A\cap(B^c\cap C^c)=A\cap(B\cup C)^c=A\setminus(B\cup C).
$$

A Venn diagram suggests the result. To *refute* an identity, one counterexample is enough: $A\setminus(B\setminus C)=(A\setminus B)\setminus C$ fails for $A=C=\{1\}$, $B=\varnothing$ (left $\{1\}$, right $\varnothing$).

### Inclusion and exclusion
<!-- ADDED: canonical, not in source notes -->
For finite sets, $\lvert A\cup B\rvert=\lvert A\rvert+\lvert B\rvert-\lvert A\cap B\rvert$, because the elements of the intersection are counted twice. For three sets,
$$
\lvert A\cup B\cup C\rvert=\lvert A\rvert+\lvert B\rvert+\lvert C\rvert-\lvert A\cap B\rvert-\lvert A\cap C\rvert-\lvert B\cap C\rvert+\lvert A\cap B\cap C\rvert.
$$
*Proof.* An element in exactly $m\ge1$ of the sets is counted $m-\binom m2+\binom m3$ times, which is $1$ for $m=1,2,3$. $\blacksquare$

## Examples
**A survey**, the use that the course project gives to sets. Of 100 people, 45 like glass, 40 want a light, 30 want a special shape; 15 want glass and light, 12 glass and shape, 10 light and shape, and 5 all three. At least one: $45+40+30-15-12-10+5=83$, so 17 want none.

Only glass: $45-15-12+5=23$. The 5 is added back because it was subtracted twice.

## See also
[[Set]], [[Logical Equivalence]], [[Boolean Algebra]], [[Power Set and Cartesian Product]], [[Truth Table]]
