---
title: "Knapsack Problem"
domain: "Optimization & Control"
course: "Integer Programming"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Módulo 2. Algunas técnicas de modelación"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Algunas técnicas de modelación (Ejemplos 3 y 5, Semana 2)"
tags: [deterministic-optimization, integer-programming, combinatorial-optimization]
---
## Definition
Given items $j=1,\dots,n$ with value $v_j>0$ and weight $w_j>0$, and a capacity $W$, the **0–1 knapsack problem** is
$$\max\sum_jv_jx_j\quad\text{s.t.}\quad\sum_jw_jx_j\le W,\quad x_j\in\{0,1\}.$$
It models any single-budget selection: projects under a capital budget, cargo under a weight limit, tasks under a time limit. Variants: the bounded/unbounded knapsack ($x_j\in\{0,\dots,u_j\}$ or $\mathbb Z_{\ge0}$), and the multidimensional knapsack (several resource constraints).

## Properties
<!-- ADDED: canonical, not in course sources -->
### LP relaxation is solved greedily
Sort the items by value density $v_j/w_j$ in decreasing order and take them whole until the next one does not fit; take that **critical item** fractionally. This greedy solution is optimal for the relaxation $0\le x_j\le1$.
*Reason.* An exchange argument: moving weight from a lower-density item to a higher-density one never decreases value. The relaxation has at most one fractional variable, and its value is the upper bound used in [[Branch and Bound]].

<!-- ADDED: canonical, not in course sources -->
### Greedy is not optimal for 0–1
Taking items by density without splitting can be arbitrarily bad. With $(v,w)=(2,1)$ and $(W,W)$ and capacity $W$, greedy takes the first item and gets $2$, while the optimum takes the second and gets $W$. Taking the better of the greedy solution and the single best item is a $\tfrac12$-approximation.

<!-- ADDED: canonical, not in course sources -->
### Dynamic programming
With integer weights, let $f(j,c)$ be the best value using items $1..j$ with capacity $c$:
$$f(j,c)=\max\{f(j-1,c),\ v_j+f(j-1,c-w_j)\ \text{if}\ w_j\le c\},\qquad f(0,c)=0 .$$
This solves the problem in $O(nW)$ time. That is pseudo-polynomial: polynomial in the numeric value $W$, not in its bit length. It is consistent with the problem being NP-hard. Compare [[Dynamic programming]] and the [[Bellman equation]].

## Examples
The course's capital-budgeting instance: $v=(16,22,12,8)$, $w=(5,7,4,3)$, $W=14$.
- **Densities:** $3.2$, $3.14$, $3$, $2.67$.
- **LP relaxation:** take items 1 and 2 (weight $12$), then half of item 3, for $16+22+6=44$.
- **0–1 optimum:** items $\{2,3,4\}$, with weight exactly $14$ and value $42$. Any set containing item 1 is worth at most $38$ ($\{1,2\}$), and $\{1,3,4\}$ gives $36$.
- **Branch and bound:** starts by branching on $x_3$, the critical item.

## See also
[[Integer Programming]], [[Branch and Bound]], [[Binary Variable Modeling Techniques]], [[Bellman equation]]
