---
title: "LP Duality"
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
source_ref: "MA2001B Tema 6 Dualidad slides (Semanas 4-5); Sesiones 17-18; OM Duality notes (course reading)"
tags: [deterministic-optimization, linear-programming, duality]
---
## Definition
Every linear program (the **primal**) has an associated **dual** LP built from the same data. For the primal in canonical max form, the dual is
$$\text{(P)}\ \max\;c^Tx\ \text{ s.t. } Ax\le b,\ x\ge0\qquad\Longleftrightarrow\qquad\text{(D)}\ \min\;b^Ty\ \text{ s.t. } A^Ty\ge c,\ y\ge0 .$$
There is one dual variable per primal constraint and one dual constraint per primal variable. The primal objective coefficients become the dual right-hand sides and vice versa, and the constraint matrix is transposed. The dual of the dual is the primal.

**Construction rules** (primal max ↔ dual min):

| Primal (max) | Dual (min) |
|---|---|
| constraint $i$ is $\le$ | $y_i\ge0$ |
| constraint $i$ is $\ge$ | $y_i\le0$ |
| constraint $i$ is $=$ | $y_i$ free |
| $x_j\ge0$ | dual constraint $j$ is $\ge$ |
| $x_j\le0$ | dual constraint $j$ is $\le$ |
| $x_j$ free | dual constraint $j$ is $=$ |

## Properties
### Weak duality
If $x$ is primal feasible and $y$ is dual feasible, then $c^Tx\le b^Ty$.
<!-- ADDED: canonical, not in course sources -->
*Proof.* $c^Tx\le(A^Ty)^Tx=y^T(Ax)\le y^Tb$, using $x\ge0$ with $A^Ty\ge c$, then $y\ge0$ with $Ax\le b$.

*Consequences.*
- Any dual feasible $y$ bounds the primal optimum from above.
- If both problems are feasible, both have optima.
- If the primal is unbounded, the dual is infeasible, and vice versa.
- If $c^Tx=b^Ty$ for feasible $x,y$, both are optimal.

### Strong duality
If the primal has an optimal solution, so does the dual, and $\max c^Tx=\min b^Ty$.
<!-- ADDED: canonical, not in course sources -->
*Proof via the simplex method.* At an optimal basis, $y^T=c_B^TB^{-1}$ satisfies $y^TA\ge c^T$ (the reduced costs of all columns are $\ge0$) and $y\ge0$ (the reduced costs of the slacks). So $y$ is dual feasible, and $b^Ty=c_B^TB^{-1}b=c^Tx^*$. Weak duality then makes $y$ optimal.

The possible pairs of outcomes are: both optimal with equal values; one unbounded and the other infeasible; or both infeasible.

### Complementary slackness
Feasible $x$ and $y$ are both optimal iff
$$y_i\,(b_i-a_i^Tx)=0\ \ \forall i\qquad\text{and}\qquad x_j\,(a^{(j)T}y-c_j)=0\ \ \forall j,$$
where $a^{(j)}$ is column $j$ of $A$.
<!-- ADDED: canonical, not in course sources -->
*Proof.* In the weak-duality chain $c^Tx\le y^TAx\le y^Tb$, both gaps are sums of nonnegative products. Equality $c^Tx=b^Ty$ holds iff every product is zero.

In words: a resource with slack has price $0$; a positively priced resource is used up; an activity that is used exactly covers the value of the resources it consumes. This is the LP case of the [[Karush–Kuhn–Tucker conditions]]: the dual variables are the [[Lagrange Multipliers]].

### Economic interpretation
If the primal allocates resources $b$ to activities with unit profits $c$, then $y_i$ is the **imputed value** (shadow price) of one unit of resource $i$.
- The dual asks for the cheapest valuation of the resources such that every activity is "paid for": $a^{(j)T}y\ge c_j$, meaning the resources an activity uses are worth at least its profit.
- At the optimum, total profit equals the total value of the resources.
- The reduced cost $a^{(j)T}y-c_j$ is the opportunity cost of making one unit of activity $j$.

This is the basis of [[Sensitivity Analysis (LP)]].

<!-- ADDED: canonical, not in course sources -->
### Where the dual is used
- Certificates of optimality: a pair $(x,y)$ with equal objective values proves both are optimal.
- The [[Dual Simplex Method]].
- Theorems of the alternative ([[Farkas' Lemma]]).
- Max-flow/min-cut and other network dualities ([[Maximum Flow Problem]]).
- Bounds in [[Branch and Bound]].

## Examples
Machines problem: $\max30x_1+20x_2$ s.t. $2x_1+x_2\le8$, $x_1+3x_2\le8$, $x\ge0$. The dual is
$$\min\;8y_1+8y_2\quad\text{s.t.}\quad2y_1+y_2\ge30,\quad y_1+3y_2\ge20,\quad y\ge0 .$$
Since $x^*=(3.2,1.6)$ has both $x_j>0$, complementary slackness makes both dual constraints tight. Solving them gives $y^*=(14,2)$, and $8\cdot14+8\cdot2=128=30(3.2)+20(1.6)$. The dual optimum is exactly the vector of shadow prices.

## See also
[[Sensitivity Analysis (LP)]], [[Dual Simplex Method]], [[Revised Simplex Method]], [[Farkas' Lemma]], [[Karush–Kuhn–Tucker conditions]], [[Lagrange Multipliers]], [[Maximum Flow Problem]]
