---
title: "Mathematical Induction"
domain: "Mathematical Foundations"
course: "Mathematical Logic"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 1, Induccion Matematica"
unit: "Proof Techniques"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "TC1003B module 1 contents list; Epp, Discrete Mathematics with Applications (4th ed.)"
tags: [computational-mathematics, mathematical-logic, proof, induction]
---
## Definition
To prove that $P(n)$ holds for every integer $n\ge n_0$:
1. **Base**: prove $P(n_0)$.
2. **Inductive step**: for an arbitrary $k\ge n_0$, suppose $P(k)$ (**inductive hypothesis**) and prove $P(k+1)$.

In **strong** induction the hypothesis is $P(n_0),\dots,P(k)$, all of them.

## Properties
### Why it is valid
It follows from the **well-ordering principle**: every non-empty set of natural numbers has a least element.
*Proof.* Suppose that the base and the step hold and that $P$ fails for some $n\ge n_0$. Let $m$ be the smallest. $m\neq n_0$ by the base, so $m-1\ge n_0$, and $P(m-1)$ is true because $m$ was the smallest. By the step, $P(m)$ is true. Contradiction. $\blacksquare$

### Strong and ordinary induction are equivalent
Strong induction on $P$ is ordinary induction on $Q(n)$: "$P(n_0)\land\dots\land P(n)$". It is not more powerful, only more comfortable when $P(k+1)$ needs something further back than $P(k)$.

### Both parts are necessary
- **Without a base**: "$n=n+1$" satisfies the step (add 1 to both sides) and is always false.
- **A step that fails for some $k$**: "all horses are the same colour". From $k$ to $k+1$, remove one horse and then another; both groups share the horses in the middle. For $k=1$ there are none in the middle, and the chain breaks at its first link.

### If the step does not come out
Prove something **stronger**. The hypothesis is also stronger, and that can make the step possible. For example, $\sum_{i=1}^n\frac1{i^2}<2$ does not yield to direct induction, and $\sum_{i=1}^n\frac1{i^2}\le2-\frac1n$ does: it is enough that $\frac1{(n+1)^2}\le\frac1n-\frac1{n+1}=\frac1{n(n+1)}$.

### Other structures
It works on anything built in steps: formulas, trees, lists. One proves it for the simplest ones and for each way of building (*structural* induction). It is the natural tool for a [[Recursive Definition]].

## Examples
**A sum.** $\sum_{i=1}^ni=\frac{n(n+1)}2$. Base: $1=\frac{1\cdot2}2$. Step:
$$
\sum_{i=1}^{k+1}i=\frac{k(k+1)}2+(k+1)=\frac{(k+1)(k+2)}2.\qquad\blacksquare
$$

**An inequality.** $2^n>n^2$ for $n\ge5$. Base: $32>25$. Step: $2^{k+1}>2k^2\ge k^2+2k+1$, because $k^2\ge2k+1$ for $k\ge3$. $\blacksquare$ It fails for $n=2,3,4$, and that is why the base matters.

**Strong.** Every integer $n\ge2$ is a product of primes. If $n$ is prime, it is done. If not, $n=ab$ with $2\le a,b<n$, and both are products of primes by hypothesis. $\blacksquare$

**A program.** For the loop `s = 0; for i in 1..n: s += i`, the **invariant** "after $k$ turns, $s=k(k+1)/2$" is proved by induction on $k$ ([[Insertion Sort]] uses the same idea).

## See also
[[Proof Methods]], [[Recursive Definition]], [[Sequences and Summations]], [[Insertion Sort]], [[Big-O Notation]]
