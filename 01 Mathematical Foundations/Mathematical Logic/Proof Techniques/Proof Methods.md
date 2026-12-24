---
title: "Proof Methods"
domain: "Mathematical Foundations"
course: "Mathematical Logic"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 1, Metodos de Demostracion"
unit: "Proof Techniques"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B module 1 contents and deck Sem3_c1 (Deduccion logica); Epp, Discrete Mathematics with Applications (4th ed.)"
tags: [computational-mathematics, mathematical-logic, proof]
---
## Definition
A **proof** is a finite sequence of statements where each one is a hypothesis, a known result, or follows from the previous ones by a rule of inference ([[Rules of Inference]]). To prove $P\to Q$:

| Method | Suppose | Reach | Because |
|---|---|---|---|
| **Direct** | $P$ | $Q$ | definition of $\to$ |
| **Contrapositive** | $\neg Q$ | $\neg P$ | $P\to Q\equiv\neg Q\to\neg P$ |
| **Contradiction** | $P$ and $\neg Q$ | something false | $\neg(P\to Q)\equiv P\land\neg Q$ |
| **Cases** | $P_1\lor\dots\lor P_n$, one at a time | $Q$ in each | $(p\lor q)\to r\equiv(p\to r)\land(q\to r)$ |

A **conjecture** is a statement that seems true and has neither a proof nor a counterexample.

## Properties
### Which one to choose
- Begin with the direct one, writing the definitions of what is given.
- If the conclusion is a negation ("is not", "does not exist") or is easier to use when denied, contrapositive or contradiction.
- If the hypothesis is an "or", cases.
- If the statement is about all natural numbers, [[Mathematical Induction]].

### Statements with quantifiers
| To prove | Do | To refute | Do |
|---|---|---|---|
| $\forall x\,P(x)$ | take an *arbitrary* $x$ | $\forall x\,P(x)$ | one **counterexample** |
| $\exists x\,P(x)$ | show one, or prove that it must exist | $\exists x\,P(x)$ | prove $\forall x\,\neg P(x)$ |

Checking many examples does not prove a "for all". $n^2+n+41$ is prime for $n=0,\dots,39$, and for $n=40$ it is $41^2$.

### Equivalence and uniqueness
- $P\leftrightarrow Q$: two proofs, $P\to Q$ and $Q\to P$.
- "There is exactly one": existence, and then that two of them must be equal.

### Frequent mistakes
- Beginning with what has to be proved and reaching something true. From something false something true can follow: $1=-1\Rightarrow1^2=(-1)^2$.
- Proving the converse.
- Choosing a particular $x$ and calling it arbitrary, or using the same letter for two things: "let $m=2k$ and $n=2k$ be even" makes them equal.
- Dividing by something that may be 0.

## Examples
**Direct.** The sum of two even numbers is even. $m=2a$, $n=2b$, so $m+n=2(a+b)$. $\blacksquare$

**Contrapositive.** If $n^2$ is even, $n$ is even. If $n=2k+1$ is odd, $n^2=2(2k^2+2k)+1$ is odd. $\blacksquare$

**Contradiction.** $\sqrt2$ is irrational. Suppose $\sqrt2=a/b$ in lowest terms. Then $a^2=2b^2$ is even, so $a=2c$. Then $4c^2=2b^2$, $b^2=2c^2$ and $b$ is even. Both are even, although the fraction was in lowest terms. $\blacksquare$

**Cases.** $n^2+n$ is even for every integer: $n(n+1)$ has an even factor, whether $n$ is even or odd. $\blacksquare$

**Existence without showing it.** There are irrationals $a,b$ with $a^b$ rational. If $\sqrt2^{\sqrt2}$ is rational, that is one. If not, $\big(\sqrt2^{\sqrt2}\big)^{\sqrt2}=\sqrt2^{\,2}=2$. $\blacksquare$

## See also
[[Rules of Inference]], [[Mathematical Induction]], [[Quantifiers]], [[Logical Equivalence]], [[Logical Entailment]]
