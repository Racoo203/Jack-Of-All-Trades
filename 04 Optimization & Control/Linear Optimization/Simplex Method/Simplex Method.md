---
title: "Simplex Method"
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
source_ref: "MA2001B Sesiones 10-13 (simplex algebraico y tabular); OM Simplex lecture notes (course reading)"
tags: [deterministic-optimization, linear-programming, simplex]
---
## Definition
The **simplex method** (Dantzig, 1947) solves an LP in standard form $\max c^Tx$ s.t. $Ax=b$, $x\ge0$ ($b\ge0$) by moving from one basic feasible solution (vertex of the [[Feasible Region]]) to an adjacent one with a better objective value, until no adjacent vertex is better.

At each step the variables split into $m$ **basic** variables (solved from the equations) and $n-m$ **nonbasic** ones (set to $0$). The **tableau** expresses the objective and the basic variables in terms of the nonbasic ones:
$$z=\bar z-\sum_{j\in N}\bar c_j\,x_j\quad(\text{row }0:\ z+\textstyle\sum_{j\in N}\bar c_jx_j=\bar z),\qquad x_{B_i}=\bar b_i-\sum_{j\in N}\bar a_{ij}x_j .$$

**Algorithm (maximization, row-0 convention $z-c^Tx=0$).**
1. *Start* from a basic feasible solution. With all constraints $\le$ and $b\ge0$, the slacks form the starting basis. Otherwise use [[Big M and Two-Phase Methods]].
2. *Optimality test.* If every row-0 coefficient $\bar c_j\ge0$, the current solution is optimal.
3. *Entering variable.* Choose a nonbasic $x_k$ with $\bar c_k<0$, usually the most negative (Dantzig's rule).
4. *Ratio test (leaving variable).* Among rows with $\bar a_{ik}>0$, find the minimum of $\bar b_i/\bar a_{ik}$. If no $\bar a_{ik}>0$, the LP is **unbounded**. Otherwise the basic variable of the minimizing row leaves.
5. *Pivot.* Divide the pivot row by $\bar a_{rk}$, eliminate $x_k$ from all other rows (including row 0), and return to step 2.

For a minimization, either maximize $-z$ or reverse the signs in steps 2–3.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Why the ratio test keeps feasibility
Increasing $x_k$ from $0$ changes row $i$ to $x_{B_i}=\bar b_i-\bar a_{ik}x_k$. Rows with $\bar a_{ik}\le0$ never go negative. The others hit zero at $x_k=\bar b_i/\bar a_{ik}$, so the smallest ratio is the largest step that keeps every variable $\ge0$. The variable that hits zero first becomes nonbasic, and the new point is the adjacent vertex.

<!-- ADDED: canonical, not in course sources -->
### Why the optimality test is correct
Row 0 says $z=\bar z-\sum_{j\in N}\bar c_jx_j$ for **every** feasible $x$, not just the current one. If all $\bar c_j\ge0$, then since $x_j\ge0$ no feasible point has $z>\bar z$. The values $\bar c_j$ are the **reduced costs**, and $\bar c_{s_i}$ for slack $s_i$ is the shadow price of constraint $i$ (see [[LP Duality]]).

<!-- ADDED: canonical, not in course sources -->
### Termination and degeneracy
Each nondegenerate pivot strictly improves $z$, and there are finitely many bases, so the method terminates. A **degenerate** BFS has a basic variable equal to $0$. Then a pivot can have step length $0$, and the method can in principle **cycle** through bases. Bland's rule (choose the lowest-index eligible entering and leaving variables) prevents cycling. Worst-case complexity is exponential (Klee–Minty cubes), but in practice the number of pivots grows roughly linearly with $m$.

### Reading special cases from the final tableau
- **Alternative optima:** a nonbasic variable has $\bar c_j=0$; pivoting it in gives another optimal vertex.
- **Unbounded:** an entering column has no positive entry.
- **Infeasible:** an artificial variable stays positive at the end of Phase 1 or the Big-M method.
- **Degenerate:** some $\bar b_i=0$.

### Matrix form
With basis matrix $B$, the tableau equals $x_B=B^{-1}b-B^{-1}Nx_N$ and $\bar c_N^T=c_B^TB^{-1}N-c_N^T$. The [[Revised Simplex Method]] works with these formulas instead of the full tableau.

<!-- ADDED: canonical, not in course sources -->
## Examples
$\max z=3x_1+5x_2$ s.t. $x_1\le4$, $2x_2\le12$, $3x_1+2x_2\le18$, $x\ge0$, with slacks $s_1,s_2,s_3$.
- **Start.** Basis $(s_1,s_2,s_3)=(4,12,18)$, $z=0$; row 0 is $z-3x_1-5x_2=0$.
- **Pivot 1.** $x_2$ enters ($-5$ is the most negative). Ratios: $12/2=6$ in row 2 and $18/2=9$ in row 3, so $s_2$ leaves. Now $x_2=6$, $s_3=6$, $z=30$, and row 0 is $z-3x_1+\tfrac52s_2=30$.
- **Pivot 2.** $x_1$ enters. Ratios: $4/1=4$ in row 1 and $6/3=2$ in row 3, so $s_3$ leaves. Now $x_1=2$, $s_1=2$, $x_2=6$, $z=36$, and row 0 is $z+\tfrac32s_2+s_3=36$.
- **Stop.** All coefficients are $\ge0$, so $(2,6)$ is optimal with $z=36$. The row-0 entries of the slacks, $(0,\tfrac32,1)$, are the shadow prices of the three constraints.

## See also
[[Linear Programming]], [[Feasible Region]], [[Big M and Two-Phase Methods]], [[Revised Simplex Method]], [[Dual Simplex Method]], [[LP Duality]], [[Sensitivity Analysis (LP)]]
