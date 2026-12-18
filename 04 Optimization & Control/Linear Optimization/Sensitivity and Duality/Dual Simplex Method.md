---
title: "Dual Simplex Method"
domain: "Optimization & Control"
course: "Linear Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Tema 4. Análisis de sensibilidad y teoría de la dualidad"
unit: "Sensitivity and Duality"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Tema 6 Dualidad slides (re-optimización, agregar restricción); Tema 4 objectives (algoritmo simplex dual)"
tags: [deterministic-optimization, linear-programming, simplex, duality]
---
## Definition
The **dual simplex method** works on a tableau that is **optimal but infeasible**: all reduced costs satisfy the optimality test (dual feasible), but some basic variable is negative. It pivots to restore primal feasibility while keeping optimality. It amounts to running the [[Simplex Method]] on the dual problem using the primal tableau.

**Algorithm (row-0 entries $\bar c_j\ge0$ throughout).**
1. If every right-hand side $\bar b_i\ge0$, stop: the solution is optimal.
2. *Leaving variable:* pick a row $r$ with $\bar b_r<0$, usually the most negative.
3. If every entry $\bar a_{rj}\ge0$, stop: the LP is **infeasible** (that row reads "nonnegative terms $=$ negative number").
4. *Entering variable:* among $j$ with $\bar a_{rj}<0$, choose the one minimizing $\left\lvert\bar c_j/\bar a_{rj}\right\rvert$ (the dual ratio test).
5. Pivot on $\bar a_{rk}$ and go to step 1.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Why the ratio test keeps optimality
After the pivot, row 0 becomes $\bar c_j-\frac{\bar c_k}{\bar a_{rk}}\bar a_{rj}$. With $\bar a_{rk}<0$, choosing the smallest $\lvert\bar c_j/\bar a_{rj}\rvert$ over the negative entries keeps every coefficient $\ge0$. Meanwhile $z$ moves monotonically toward the optimum from the "too good" side (down for a max, up for a min). It is the mirror image of the primal ratio test.

### When to use it
- **Re-optimization after a change:** a new constraint violated by the current optimum, or a right-hand side changed beyond its range (see [[Sensitivity Analysis (LP)]]). The old optimal basis is still dual feasible, so there is no need to start over.
- **Problems with $\ge$ constraints and nonnegative costs** in a min problem. Multiplying the $\ge$ rows by $-1$ gives a slack basis that is dual feasible but primal infeasible, which avoids the artificial variables of [[Big M and Two-Phase Methods]].
- **Inside [[Branch and Bound]]:** each branch adds one bound to an already-optimal LP.

<!-- ADDED: canonical, not in course sources -->
## Examples
$\min z=3x_1+2x_2$ subject to $3x_1+x_2\ge3$, $4x_1+3x_2\ge6$, $x_1+x_2\le3$, $x\ge0$. Writing the $\ge$ rows as $-3x_1-x_2+s_1=-3$ and $-4x_1-3x_2+s_2=-6$ gives the starting basis $(s_1,s_2,s_3)=(-3,-6,3)$. The costs $3,2\ge0$ already pass the optimality test of a min problem.
1. **First pivot.** $s_2=-6$ leaves. Ratios $\lvert3/(-4)\rvert=0.75$ and $\lvert2/(-3)\rvert\approx0.67$, so $x_2$ enters. Now $x_2=2$, $z=4$, and $s_1=-1$ is still negative.
2. **Second pivot.** $s_1$ leaves; its row is $-\tfrac53x_1-\tfrac13s_2+s_1=-1$. Ratios $\frac{1/3}{5/3}=0.2$ for $x_1$ and $\frac{2/3}{1/3}=2$ for $s_2$, so $x_1$ enters.
3. **Result.** $x=(0.6,1.2)$, $s_3=1.2$, $z=4.2$, all feasible, so the solution is optimal. The final row 0 is $z=4.2+0.2s_1+0.6s_2$, so the dual prices of the two $\ge$ constraints are $0.2$ and $0.6$.

## See also
[[Simplex Method]], [[LP Duality]], [[Sensitivity Analysis (LP)]], [[Branch and Bound]], [[Big M and Two-Phase Methods]]
