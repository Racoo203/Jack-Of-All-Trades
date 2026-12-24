---
title: "Boolean Algebra"
domain: "Mathematical Foundations"
course: "Mathematical Logic"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 1, Equivalencias Logicas"
unit: "Boolean Algebra"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B decks Sem1_c3 and Sem2_c1_1 (Logica proposicional, Equivalencias logicas)"
tags: [computational-mathematics, mathematical-logic, boolean-algebra]
---
## Definition
A **Boolean algebra** is a set $B$ with two operations $+$ and $\cdot$, a complement $'$ and two distinct elements $0$ and $1$, such that for all $p,q,r$:

| Law | Sum | Product |
|---|---|---|
| Commutative | $p+q=q+p$ | $pq=qp$ |
| Distributive | $p+qr=(p+q)(p+r)$ | $p(q+r)=pq+pr$ |
| Identity | $p+0=p$ | $p\cdot1=p$ |
| Complement | $p+p'=1$ | $p\,p'=0$ |

The smallest is $\{0,1\}$ with *or*, *and*, *not*. It is the algebra of digital circuits. The course writes each law in two notations:

| Logic | Computing | Sets |
|---|---|---|
| $p\lor q$ | $p+q$ | $A\cup B$ |
| $p\land q$ | $pq$ | $A\cap B$ |
| $\neg p$ | $p'$ | $A^c$ |
| F, T | 0, 1 | $\varnothing$, $U$ |

Order of operations: complement, product, sum.

## Properties
### Duality
Exchanging $+$ with $\cdot$ and $0$ with $1$ turns each axiom into the other of its row. So the dual of every theorem is a theorem, and only half need a proof.

### Derived laws
**Idempotent**, $p+p=p$: $\ p+p=(p+p)\cdot1=(p+p)(p+p')=p+pp'=p+0=p$.

**Domination**, $p+1=1$: $\ p+1=(p+1)(p+p')=p+1\cdot p'=p+p'=1$.

**Absorption**, $p+pq=p$: $\ p\cdot1+pq=p(1+q)=p\cdot1=p$.

**Associativity** also follows from the four axioms, with a longer proof.

**The complement is unique.** If $p+q=1$ and $pq=0$, then
$$
q=q\cdot1=q(p+p')=qp+qp'=0+qp'=pp'+qp'=(p+q)p'=p'.
$$

**De Morgan**, $(p+q)'=p'q'$. By uniqueness it is enough to check that $p'q'$ acts as the complement of $p+q$:
$$
\begin{aligned}
(p+q)+p'q'&=(p+q+p')(p+q+q')=1\cdot1=1,\\
(p+q)\,p'q'&=pp'q'+qp'q'=0+0=0.\qquad\blacksquare
\end{aligned}
$$

### Normal forms
Every function $f:\{0,1\}^n\to\{0,1\}$ is the sum of its **minterms**: one product for each row of the [[Truth Table]] with value 1, with $p$ if the variable is 1 and $p'$ if it is 0. Each product is 1 only in its row. So $\{',\cdot,+\}$ is enough for any circuit ([[Conjunctive Normal Form]]).

### It is not ordinary algebra
$p+p=p$ and $p+pq=p$. There is no subtraction or division: from $p+q=p+r$ it does not follow that $q=r$ (take $p=1$).

## Examples
**From the course.**
$$
\begin{aligned}
(ab'+ac')'&=(ab')'(ac')'=(a'+b)(a'+c)&&\text{De Morgan}\\
&=a'+bc&&\text{distributive}
\end{aligned}
$$
$$
t(t'+q)'+tq=t\,t\,q'+tq=t(q'+q)=t .
$$

## See also
[[Logic Gates]], [[Karnaugh Map]], [[Logical Equivalence]], [[Set Operations]], [[Truth Table]], [[Conjunctive Normal Form]]
