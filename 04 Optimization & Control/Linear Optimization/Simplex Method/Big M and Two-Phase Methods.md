---
title: "Big M and Two-Phase Methods"
domain: "Optimization & Control"
course: "Linear Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Tema 3. El método gráfico y el método simplex"
unit: "Simplex Method"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Sesión 12 (simplex tabular y método de las grandes M); Tema 3 objectives (dos fases, problemas infactibles)"
tags: [deterministic-optimization, linear-programming, simplex]
---
## Definition
When an LP has $\ge$ or $=$ constraints, the slacks do not give a starting basic feasible solution. Both methods add an **artificial variable** $a_i\ge0$ to each such row (after subtracting a surplus for $\ge$ rows), so that the artificials and remaining slacks form an obvious starting basis. They then drive the artificials to zero.
- **Big M method.** Penalize the artificials in the objective: for a max, use $\max\,c^Tx-M\sum_ia_i$; for a min, use $\min\,c^Tx+M\sum_ia_i$, where $M$ is a number much larger than any other coefficient. Then run the [[Simplex Method]] once.
- **Two-phase method.** *Phase 1:* $\min w=\sum_ia_i$ subject to the original constraints. If $w^*>0$, the original LP is infeasible. If $w^*=0$, the final basis (after pivoting out any artificial at zero level) is a BFS of the original problem. *Phase 2:* drop the artificial columns, restore the original objective, and continue with the simplex method from that basis.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Preparing row 0
The artificials are basic at the start, so row 0 must be rewritten without them. Subtract $M$ times (Big M) or $1$ times (Phase 1) each artificial row from row 0. Forgetting this is the most common hand error: the "optimality test" then reads a row 0 that is not in canonical form.

### Detecting infeasibility
- Big M: if the final optimal tableau still has an artificial at a positive level, the original LP is infeasible (for $M$ large enough).
- Two-phase: infeasible iff $w^*>0$. This test does not depend on choosing $M$.

<!-- ADDED: canonical, not in course sources -->
### Which to use
The Big M method is simple by hand but numerically fragile on a computer: mixing $M$ with ordinary coefficients causes round-off. Software uses the two-phase method (or treats $M$ symbolically). Both pass through the same sequence of bases when $M$ is treated as symbolically huge.

<!-- ADDED: canonical, not in course sources -->
## Examples
**Big M.** Minimize $2x_1+3x_2$ subject to $\tfrac12x_1+\tfrac14x_2\le4$, $x_1+3x_2\ge20$, $x_1+x_2=10$, $x\ge0$. Introduce slack $s_1$, surplus $e_2$, and artificials $a_2,a_3$:
$$\min\;2x_1+3x_2+M(a_2+a_3)$$
$$\text{s.t.}\quad\tfrac12x_1+\tfrac14x_2+s_1=4,\quad x_1+3x_2-e_2+a_2=20,\quad x_1+x_2+a_3=10 .$$
The starting basis is $(s_1,a_2,a_3)$. After eliminating $a_2,a_3$ from row 0, the simplex method drives both artificials out and ends at $x=(5,5)$ with $z=25$. This matches the [[Feasible Region]] picture: the optimum is where $x_1+3x_2=20$ meets $x_1+x_2=10$.

**Infeasible case.** Adding $x_1+x_2\le8$ to the same problem contradicts $x_1+x_2=10$. Phase 1 then ends with $w^*=2$.

## See also
[[Simplex Method]], [[Dual Simplex Method]], [[Feasible Region]], [[Linear Programming]]
