---
title: "First-order stochastic dominance"
domain: "Finance & Markets"
course: "Utility Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 1 (Utility Theory and Investment Risk)"
unit: "Stochastic Dominance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 1 slides (Risk); problem sheet for topic 2"
tags: [mathematics-of-portfolios, utility-theory, stochastic-dominance]
---
## Definition
Let $F_A$ and $F_B$ be the distribution functions of the returns of $A$ and $B$. $A$ **dominates $B$ in the first order** if
$$
F_A(x)\le F_B(x)\ \text{ for all }x,\qquad F_A(x)<F_B(x)\ \text{ for some }x .
$$
For every level $x$, $A$ has at most the same probability of ending below it. In a graph, the curve of $A$ is never above that of $B$.

**Absolute** dominance is stronger: $A$ returns more than $B$ in every state of the world. It is rare.

## Properties
### Everyone who prefers more to less chooses $A$
$A$ dominates $B$ weakly ($F_A\le F_B$) if and only if $E[U(A)]\ge E[U(B)]$ for **every** increasing $U$.

*Proof* (values in $[a,b]$, $U$ differentiable). Integrating by parts, $E[U(X)]=U(b)-\int_a^bU'(x)F_X(x)\,dx$. So
$$
E[U(A)]-E[U(B)]=\int_a^bU'(x)\,\big(F_B(x)-F_A(x)\big)\,dx\ge0 .
$$
Conversely, for each $t$ use the increasing function $U(x)=\mathbf 1\{x>t\}$: $E[U(X)]=1-F_X(t)$, and the inequality gives $F_A(t)\le F_B(t)$. $\blacksquare$

It is only necessary to assume [[Non-satiation]], with nothing about risk.

### Consequences
- $E[A]>E[B]$, taking $U(x)=x$. The converse is false.
- Every quantile of $A$ is at least that of $B$, so its [[Value at Risk]] is not greater at any level.
- It says nothing of variance: $A$ can be more variable.
- First order implies second ([[Second-order stochastic dominance]]).

### It is a partial order
If the curves cross, neither dominates, and that is the usual case ([[Partial Order]]).

### Dominance is about distributions
$A$ can dominate $B$ and still return less in some state. What is true is that there are $A'$ and $B'$ with the same distributions and $A'\ge B'$ always: use $F_A^{-1}(U)$ and $F_B^{-1}(U)$ with the same uniform $U$ ([[Inverse Transform Sampling]]).

## Examples
**From the course.** $X$: 5 % or 7 % with probability ½. $Z$: 6 % or 8 % with probability ½.

| Return | $F_X$ | $F_Z$ |
|---|---|---|
| 5 % | 0.5 | 0 |
| 6 % | 0.5 | 0.5 |
| 7 % | 1 | 0.5 |
| 8 % | 1 | 1 |

$F_Z\le F_X$ in every row, and strictly in two: $Z$ dominates. If they are independent, $X$ still returns more than $Z$ with probability ¼ (7 % against 6 %).

**They cross** (course). $A$: 1, 4, 9 with probabilities 0.2, 0.6, 0.2. $B$: 2, 4, 7 with 0.1, 0.2, 0.7. At 4, $F_A=0.8>F_B=0.3$; at 7, $F_A=0.8<F_B=1$. There is no first-order dominance.

## See also
[[Second-order stochastic dominance]], [[Non-satiation]], [[Expected utility]], [[Value at Risk]], [[Partial Order]]
