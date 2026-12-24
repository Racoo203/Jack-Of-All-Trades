---
title: "Countable and Uncountable Sets"
domain: "Mathematical Foundations"
course: "Set Theory"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Cantor's arguments, standard textbook proofs"
tags: [set-theory, sets, cardinality]
---
## Definition
Two sets have the same **cardinality** if there is a bijection between them ([[Injective, Surjective and Bijective Functions]]). A set is **countable** if it is finite or has the cardinality of $\mathbb N$, that is, if its elements can be put in a list $a_1,a_2,a_3,\dots$ where each one appears at some finite position. If not, it is **uncountable**.

## Properties
### $\mathbb Z$ and $\mathbb Q$ are countable
$\mathbb Z$: $0,1,-1,2,-2,\dots$ For the positive rationals, list the fractions $p/q$ by the value of $p+q$, and skip those already seen. Each group is finite, so every fraction arrives. Then alternate the signs. $\blacksquare$

### A countable union of countable sets is countable
If $A_i=\{a_{i1},a_{i2},\dots\}$, go through the $a_{ij}$ by increasing $i+j$. (To choose a list for each set at the same time, the axiom of countable choice is used.) $\blacksquare$

### $(0,1)$ is uncountable
*Proof (Cantor's diagonal).* Suppose there is a list $x_1,x_2,\dots$ with decimals $x_i=0.d_{i1}d_{i2}d_{i3}\dots$ Define $y=0.e_1e_2\dots$ with $e_i=5$ if $d_{ii}\ne5$, and $e_i=6$ if $d_{ii}=5$. Then $y\in(0,1)$ and differs from each $x_i$ in the $i$-th decimal. As $y$ has only 5s and 6s, it has no other decimal expansion, so $y$ is not in the list. Contradiction. $\blacksquare$

So $\mathbb R$ is uncountable, and so are the irrationals: if they were countable, $\mathbb R$ would be the union of two countable sets.

### Cantor's theorem
No $f:A\to\mathcal P(A)$ is surjective, so $\mathcal P(A)$ is always larger than $A$.
*Proof.* Let $D=\{a\in A\mid a\notin f(a)\}$. If $D=f(d)$, then $d\in D\iff d\notin f(d)=D$, a contradiction. $\blacksquare$ It is the diagonal argument again, and that of Russell's paradox ([[Set]]).

## Examples
**There are problems that no program solves.** Programs are finite texts over a finite alphabet, so there are countably many. The functions $\mathbb N\to\{0,1\}$ correspond to the subsets of $\mathbb N$, which are uncountable. Almost all of them have no program.

**In probability.** Countable additivity makes any countable set have probability zero under a continuous distribution, although each of its points is "possible". For an uncountable union the argument does not work, and must not: $(0,1)$ itself is a union of points.

## See also
[[Injective, Surjective and Bijective Functions]], [[Set]], [[Power Set and Cartesian Product]], [[Measurable Space]], [[NP-Hardness]]
