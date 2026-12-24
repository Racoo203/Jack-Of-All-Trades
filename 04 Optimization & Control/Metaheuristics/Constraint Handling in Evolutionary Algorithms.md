---
title: "Constraint Handling in Evolutionary Algorithms"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "Actividades: mochila, partición y coloración de grafos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 Actividad 4 (Algoritmo genético: problema de la mochila); Eiben & Smith, Introduction to Evolutionary Computing (2e), ch. 13"
tags: [bioinspired-algorithms, metaheuristics, evolutionary-algorithms, constraints]
---
## Definition
Crossover and mutation know nothing about constraints, so a [[Genetic Algorithm]] on a constrained problem produces infeasible children. **Constraint handling** is the rule for what to do with them.

| Approach | Rule |
|---|---|
| Penalty | keep them, but lower their fitness according to the violation |
| Death penalty | reject them, or give them the worst fitness |
| Repair | change them into a feasible solution |
| Closed operators | choose an encoding and operators that never leave the feasible set |

The course activity compares two of these on the [[Knapsack Problem]]: allowing infeasible individuals, and allowing only feasible ones.

## Properties
### Penalties
For $\max f(x)$ subject to $g(x)\le0$, maximise
$$F(x)=f(x)-\mu\max\{0,g(x)\}.$$
With $\mu$ too small, the best penalised point is infeasible. With $\mu$ too large, the method behaves like a death penalty and loses useful material near the boundary. The same trade-off appears in [[Penalty and Merit Functions]].

<!-- ADDED: canonical, not in course sources -->
### A penalty that is large enough for the knapsack
*Claim.* With integer weights and excess $e(x)=\max\{0,\sum w_jx_j-W\}$, any $\mu\ge\max_jv_j$ guarantees that some feasible solution maximises $F=\sum v_jx_j-\mu\,e(x)$.

*Proof.* Let $x$ be infeasible, so $e(x)\ge1$, and remove any selected item $j$. The value drops by $v_j$. The excess is an integer and falls by at least 1, because $w_j\ge1$ and $e(x)\ge1$. So $F$ changes by at least $-v_j+\mu\ge0$. Repeat until the solution is feasible. $\square$

A smaller $\mu$, such as the average value per unit of weight, gives no such guarantee: a solution that is one unit overweight pays almost nothing. In that case the algorithm must remember the best **feasible** solution separately.

### Why keep infeasible solutions
The optimum of a constrained problem often lies on the boundary of the feasible set, and the shortest path to it may cross the infeasible side. Two feasible knapsacks may also be separated by an exchange of two items, whose first half is overweight.

### Repair
For the knapsack, drop the selected items with the lowest $v_j/w_j$ until the load fits, then add any item that still fits, best ratio first. Every child is then feasible and cannot be improved by adding an item. The price is that the repair rule is specific to the problem and costs time.

### Closed operators
For permutations, the order-based operators of [[Crossover and Mutation Operators]] never leave the feasible set. For a balanced bisection ([[Graph Partitioning]]), exchanging one node from each side keeps the sizes equal, while flipping one bit does not.

## Examples
**The 20-container instance of the course** (capacity 800 t; data in [[Knapsack Problem]]). The exact optimum is 18,103. A genetic algorithm with 60 individuals, 60 generations, tournaments of 3, one-point crossover and $p_m=0.05$ was run 100 times with each rule:

| Rule | Runs that reached 18,103 | Mean | Worst |
|---|---|---|---|
| Penalty, $\mu=\max_jv_j/w_j\approx32.8$, best feasible recorded | 100 | 18,103 | 18,103 |
| Death penalty | 76 | 18,069 | 17,818 |
| Repair | 100 | 18,103 | 18,103 |

Rejecting infeasible solutions was the weakest rule here. The numbers belong to this instance and these parameters.

## See also
[[Genetic Algorithm]], [[Crossover and Mutation Operators]], [[Knapsack Problem]], [[Penalty and Merit Functions]], [[Graph Coloring]], [[Graph Partitioning]]
