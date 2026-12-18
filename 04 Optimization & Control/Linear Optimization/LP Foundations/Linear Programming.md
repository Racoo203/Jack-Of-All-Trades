---
title: "Linear Programming"
domain: "Optimization & Control"
course: "Linear Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Tema 1. Introducción a la investigación de operaciones"
unit: "LP Foundations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Modelación de problemas de optimización (Clase 1, Semana 1); Tema 1 objectives"
tags: [deterministic-optimization, linear-programming]
---
## Definition
A **linear program** (LP) optimizes a linear objective over decision variables subject to linear equality and inequality constraints:
$$\max_{x\in\mathbb R^n}\;c^Tx\quad\text{s.t.}\quad Ax\le b,\;x\ge0$$
(the "canonical" form; a minimization or $\ge$/$=$ rows are handled by the conversions below). A formulation has four parts, in the course's order: **sets and parameters**, **decision variables**, **constraints**, and the **objective function**, plus the sign (nature) of the variables.

Linear programming is the core model of **operations research** (*investigación de operaciones*): the scientific approach to decisions about allocating scarce resources. A study runs through problem definition, mathematical formulation, solution, model testing and improvement, control of the solution, and implementation (compare [[Problem-Solving Cycle for Mathematical Modeling]]).

## Properties
### Assumptions of the model
An LP is only a valid model when these hold:
- **Proportionality.** Each activity's contribution to the objective and to each constraint is proportional to its level (no setup costs, no economies of scale).
- **Additivity.** Total contributions are the sums of the individual ones (no interaction terms).
- **Divisibility.** Variables may take fractional values. When they cannot, the model is [[Integer Programming]].
- **Certainty.** All parameters $c,A,b$ are known constants. [[Sensitivity Analysis (LP)]] measures how much that matters; [[Two-Stage Stochastic Programming]] drops the assumption.

### Standard form and conversions
The simplex method works with the **standard form** $\max c^Tx$ s.t. $Ax=b$, $x\ge0$, $b\ge0$. Any LP can be brought to it:
- $\min c^Tx\iff\max(-c)^Tx$, with the optimal value changing sign.
- $a_i^Tx\le b_i$ becomes $a_i^Tx+s_i=b_i$ with a **slack** variable $s_i\ge0$, the unused resource.
- $a_i^Tx\ge b_i$ becomes $a_i^Tx-e_i=b_i$ with a **surplus** variable $e_i\ge0$.
- A free variable $x_j$ becomes $x_j=x_j^+-x_j^-$ with $x_j^\pm\ge0$; $x_j\le0$ becomes $x_j=-x_j'$.
- A row with $b_i<0$ is multiplied by $-1$, which flips an inequality.

### Possible outcomes
Exactly one of these happens: the LP is **infeasible** (empty [[Feasible Region]]); it is **unbounded** (the objective improves without limit); or it has an optimal solution, which may be unique or one of infinitely many (alternative optima). If an optimum exists, one is attained at a vertex of the feasible region (see [[Feasible Region]]), which is what the [[Simplex Method]] exploits.

<!-- ADDED: canonical, not in course sources -->
### Convexity
The feasible set is a convex polyhedron and the objective is linear (both convex and concave), so every local optimum is global. LP is the simplest case of the [[Nonlinear Programming Problem]], and its optimality conditions are the [[Karush–Kuhn–Tucker conditions]] with linear data, which is [[LP Duality]].

### Solvers
Small models are solved by hand (graphical method, simplex tableau). Larger ones use Excel Solver (Simplex LP engine) or an algebraic modeling language such as GAMS, which the course used. Modern codes use the revised simplex method or interior-point methods (see [[Barrier Method]]).

## Examples
**Product mix (the course's opening problem).** A dealer earns \$3000 per car and \$4000 per van, can get at most 300 cars and 200 vans a month, and needs 2 h of shop time per car and 3 h per van, with 900 h available. With $x_1$ cars and $x_2$ vans:
$$\max\;3000x_1+4000x_2\quad\text{s.t.}\quad x_1\le300,\;x_2\le200,\;2x_1+3x_2\le900,\;x_1,x_2\ge0 .$$
The optimum is $x=(300,100)$ with profit \$1,300,000; the graphical solution is in [[Feasible Region]].

## See also
[[Feasible Region]], [[Classic Linear Programming Models]], [[Simplex Method]], [[LP Duality]], [[Sensitivity Analysis (LP)]], [[Integer Programming]], [[Minimum-Cost Flow Problem]]
