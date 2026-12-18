---
title: "Branch and Bound"
domain: "Optimization & Control"
course: "Integer Programming"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Reto - Sesiones 8-10. Programación entera"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Reto Sesión 10 (Programación entera, método de ramificación y acotamiento)"
tags: [deterministic-optimization, integer-programming, algorithms]
---
## Definition
**Branch and bound** (B&B) solves an [[Integer Programming|integer program]] by implicit enumeration. It splits the feasible set into subproblems (**branching**) and solves each subproblem's LP relaxation to get a bound. It discards (**fathoms**) any subproblem that cannot contain a better solution than the best integer solution found so far, the **incumbent**.

**Algorithm (maximization).**
1. Solve the LP relaxation of the root. Set the incumbent value $z^\ast=-\infty$.
2. Select an active subproblem and solve its LP relaxation, with value $z_{LP}$ and solution $x_{LP}$.
3. Fathom it if:
   - (a) the LP is infeasible; or
   - (b) $z_{LP}\le z^\ast$ (bound); or
   - (c) $x_{LP}$ is integral, in which case it becomes the new incumbent if $z_{LP}>z^\ast$.
4. Otherwise pick a fractional $x_j=f$ and create two children by adding $x_j\le\lfloor f\rfloor$ and $x_j\ge\lceil f\rceil$.
5. Repeat until no active subproblems remain. The incumbent is optimal.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Correctness
Every integer-feasible point satisfies one of $x_j\le\lfloor f\rfloor$ or $x_j\ge\lceil f\rceil$, so branching loses no integer solution while cutting off the fractional $x_{LP}$. A child's LP value is never better than its parent's, since it has more constraints. So a node whose bound is no better than the incumbent cannot lead to an improvement. With bounded integer variables the tree is finite, so the algorithm terminates with an optimal solution, or proves the IP infeasible.

<!-- ADDED: canonical, not in course sources -->
### Search strategy
- **Depth-first** finds an incumbent quickly, which then prunes the rest.
- **Best-bound first** proves optimality with fewer nodes but more memory.
- Solvers report the **gap** between the best bound and the incumbent, and can stop early at a tolerance.
- Each child LP is its parent's with one extra bound, so it is re-optimized with the [[Dual Simplex Method]].

### Binary problems
For BIPs the branches are $x_j=0$ and $x_j=1$. For the [[Knapsack Problem]] the LP relaxation is solved greedily by ratio, which makes hand B&B fast.

<!-- ADDED: canonical, not in course sources -->
## Examples
$\max z=5x_1+8x_2$ s.t. $x_1+x_2\le6$, $5x_1+9x_2\le45$, $x\in\mathbb Z_{\ge0}^2$.

| Node | Added bounds | LP solution | $z_{LP}$ | Result |
|---|---|---|---|---|
| 0 | none | $(2.25,3.75)$ | 41.25 | branch on $x_2$ |
| 1 | $x_2\le3$ | $(3,3)$ | 39 | integral: incumbent $39$ |
| 2 | $x_2\ge4$ | $(1.8,4)$ | 41 | branch on $x_1$ |
| 3 | $x_2\ge4$, $x_1\ge2$ | none | | infeasible |
| 4 | $x_2\ge4$, $x_1\le1$ | $(1,4.44)$ | 40.56 | branch on $x_2$ |
| 5 | node 4 and $x_2\le4$ | $(1,4)$ | 37 | fathomed by bound ($37\le39$) |
| 6 | node 4 and $x_2\ge5$ | $(0,5)$ | 40 | integral: new incumbent $40$ |

No active nodes remain, so $x^\ast=(0,5)$ with $z^\ast=40$. Rounding the root solution would not have found it.

## See also
[[Integer Programming]], [[Knapsack Problem]], [[Dual Simplex Method]], [[Binary Variable Modeling Techniques]], [[Linear Programming]]
