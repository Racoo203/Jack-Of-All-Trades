---
title: "Multi-Objective Optimization"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "4. Algoritmos evolutivos avanzados (opcional)"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 deck Multimodal and Multi-objective Optimization (Multi-Objective Optimisation); Deb, Multi-Objective Optimization using Evolutionary Algorithms (2001)"
tags: [bioinspired-algorithms, metaheuristics, multi-objective-optimization, pareto]
---
## Definition
A **multi-objective problem** maximises $f=(f_1,\dots,f_m):\mathcal X\to\mathbb R^m$ with objectives that conflict. There is usually no point that is best in all of them, so the answer is a set of trade-offs.

**Pareto dominance** (maximisation). $y$ **dominates** $x$, written $y\succ x$, if
$$f_i(y)\ge f_i(x)\ \text{for all }i,\quad\text{and}\quad f_i(y)>f_i(x)\ \text{for at least one }i.$$
If only the first condition is required, $y$ **weakly dominates** $x$. If neither weakly dominates the other, they are **incomparable**.

- $x$ is **Pareto optimal** if no point of $\mathcal X$ dominates it.
- The **Pareto set** is the set of all Pareto-optimal decision vectors $x$.
- The **Pareto front** is its image $f(x)$ in objective space.

To minimise an objective, change its sign.

## Properties
### Dominance is a strict partial order
- *Irreflexive:* no point is strictly better than itself in some objective.
- *Transitive:* if $z\succ y$ and $y\succ x$, then $f_i(z)\ge f_i(y)\ge f_i(x)$ for all $i$, and the inequality is strict where $y\succ x$ is strict.

It is not total, which is why incomparable solutions exist. In a finite set, every dominated point is dominated by some Pareto-optimal one: follow the chain of dominating points, which cannot return to an earlier point and so must end.

<!-- ADDED: canonical, not in course sources -->
### Weighted sums find only part of the front
*If $w_i>0$ for all $i$ and $x^*$ maximises $\sum_iw_if_i(x)$, then $x^*$ is Pareto optimal.*

*Proof.* If $y\succ x^*$, then $\sum w_if_i(y)>\sum w_if_i(x^*)$, a contradiction. $\square$

The converse fails. Take three solutions with values $(0,8)$, $(3,3)$ and $(8,0)$. None dominates another, so all three are Pareto optimal. For weights $w$ and $1-w$, however, the middle one scores $3$ and the best extreme scores $\max\{8w,\,8(1-w)\}\ge4$. No weighting ever chooses it. Points in a non-concave part of the front are invisible to weighted sums.

The **$\varepsilon$-constraint method** reaches them: maximise $f_1$ subject to $f_i\ge\varepsilon_i$ for the others, and vary the $\varepsilon_i$.

### Two goals of an algorithm
1. **Convergence:** come close to the true front.
2. **Spread:** cover all of it evenly.

An evolutionary population suits this, because one run returns many trade-offs. Known algorithms are PAES, SPEA2, [[NSGA-II]], IBEA and SMS-EMOA. The final choice between Pareto-optimal solutions belongs to the decision maker and needs preferences that the problem does not contain.

### Difference from multimodal optimisation
[[Niching Methods]] look for several solutions of **one** objective. Here several objectives compete, and the solutions differ in value.

## Examples
**LOTZ** (leading ones, trailing zeros). For $x\in\{0,1\}^n$, maximise both the number of ones before the first zero and the number of zeros after the last one. For example, $11010\mapsto(2,1)$ and $10110\mapsto(1,1)$, so the first dominates the second.

*The Pareto set is $\{1^i0^{n-i}:0\le i\le n\}$.* If $x$ has $a$ leading ones and $b$ trailing zeros, then $a+b\le n$. Equality holds only for $1^a0^b$. Points with $a+b=n$ cannot dominate one another. If $a+b<n$, then $1^{n-b}0^b$ has value $(n-b,b)$ with $n-b>a$, and it dominates $x$. $\square$

For $n=4$ the front is $(0,4),(1,3),(2,2),(3,1),(4,0)$: 5 of the 16 strings.

**Portfolios.** Maximising expected return and minimising variance is a two-objective problem, and its Pareto front is the [[Efficient frontier]].

## See also
[[NSGA-II]], [[Niching Methods]], [[Efficient frontier]], [[Mapper Hyperparameter Ranking]], [[Genetic Algorithm]], [[Convex Set]]
