---
title: "Integer Programming"
domain: "Optimization & Control"
course: "Integer Programming"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Módulo 2. Algunas técnicas de modelación"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Algunas técnicas de modelación (Clase 1, Semana 2); Reto Sesiones 8-9 (formulación de programación entera)"
tags: [deterministic-optimization, integer-programming]
---
## Definition
An **integer program** is a [[Linear Programming|linear program]] in which some or all variables must take integer values:
- **IP** (pure integer): all variables integer;
- **MIP** (mixed integer): some integer, some continuous;
- **BIP** (binary integer): variables restricted to $\{0,1\}$, used for yes/no decisions.

$$\max\;c^Tx\quad\text{s.t.}\quad Ax\le b,\ x\ge0,\ x_j\in\mathbb Z\ (j\in I).$$
Integrality is what lets linear models express indivisible units, logical conditions, fixed costs and combinatorial choices (see [[Binary Variable Modeling Techniques]]).

## Properties
### LP relaxation and bounds
Dropping integrality gives the **LP relaxation**. Its feasible set contains the IP's, so for a max problem $z_{LP}^*\ge z_{IP}^*$: the relaxation gives an upper bound. If the relaxation's optimum happens to be integral, it solves the IP. Any feasible integer point gives a lower bound. [[Branch and Bound]] closes the gap between the two.

<!-- ADDED: canonical, not in course sources -->
### Rounding is not enough
Rounding the LP optimum can be infeasible, or feasible but far from optimal. The integer optimum need not be near the LP optimum at all.
- In $\max5x_1+8x_2$ s.t. $x_1+x_2\le6$, $5x_1+9x_2\le45$, the LP optimum is $(2.25,3.75)$. Rounding to $(2,4)$ violates the second constraint, and rounding down to $(2,3)$ gives $34$. The true integer optimum is $(0,5)$ with $40$.

<!-- ADDED: canonical, not in course sources -->
### Computational difficulty
General IP is [[NP-Hardness|NP-hard]]: the [[Knapsack Problem]] and the [[Traveling Salesman Problem|travelling salesman problem]] are special cases, and no polynomial algorithm is known. Practical solvers combine [[Branch and Bound]] with cutting planes (valid inequalities that cut off fractional LP points) and heuristics. Model strength matters: a formulation whose relaxation is tighter (closer to the convex hull of the integer points) solves much faster. That is why the smallest valid big-$M$ is preferred.

<!-- ADDED: canonical, not in course sources -->
### When LP gives integers for free
If $A$ is **totally unimodular** (every square submatrix has determinant $0$ or $\pm1$) and $b$ is integral, every vertex of $\{Ax\le b,\ x\ge0\}$ is integral. So the LP relaxation solves the IP. Node–arc incidence matrices of networks are totally unimodular, which is why the [[Transportation Problem]], the [[Assignment Problem]] and the [[Minimum-Cost Flow Problem]] can be solved as LPs.

## Examples
**Capital budgeting** (course example). Four investments have net present values $16,22,12,8$ (thousand dollars) and cash requirements $5,7,4,3$, with a budget of $14$. With $x_j\in\{0,1\}$:
$$\max16x_1+22x_2+12x_3+8x_4\quad\text{s.t.}\quad5x_1+7x_2+4x_3+3x_4\le14 .$$
This is a [[Knapsack Problem]]: the optimum invests in 2, 3 and 4 for an NPV of $42$, while the LP relaxation gives $44$. Logical side conditions (at most two investments; if 2 then 1; 2 excludes 4) are added with [[Binary Variable Modeling Techniques]].

## See also
[[Binary Variable Modeling Techniques]], [[Branch and Bound]], [[Knapsack Problem]], [[Linear Programming]], [[Assignment Problem]], [[Vehicle Routing Problem]], [[Determinant]]
