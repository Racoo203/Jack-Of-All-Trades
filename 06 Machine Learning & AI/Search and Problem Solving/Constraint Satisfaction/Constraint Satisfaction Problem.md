---
title: "Constraint Satisfaction Problem"
domain: "Machine Learning & AI"
course: "Search and Problem Solving"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "4. Búsqueda con información parcial, incertidumbre y restricciones"
unit: "Constraint Satisfaction"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S07 (CSP), Ejercicio 7, Actividad 5, sample code (region colouring, magic triangle); Russell & Norvig, AIMA 4e, §6.1"
tags: [intelligent-agents, constraint-satisfaction, combinatorial-optimization]
---
## Definition
A **constraint satisfaction problem** (CSP) is a triple $(X,D,C)$:
- variables $X=\{X_1,\dots,X_n\}$;
- domains $D=\{D_1,\dots,D_n\}$, the possible values of each variable;
- constraints $C$, each a relation on a subset of the variables that lists the allowed combinations.

An **assignment** gives values to some variables. It is **consistent** if it violates no constraint and **complete** if it covers every variable. A **solution** is a complete, consistent assignment. If an objective must also be optimised, it is a constraint *optimisation* problem.

**Constraint programming** is the wider practice of stating a problem as constraints and leaving the search to a solver. Finite domains give combinatorial problems; infinite domains need algebraic or numerical methods.

## Properties
### Types of constraint
- By arity: **unary** ($X\ne3$), **binary** ($X\ne Y$), **$n$-ary** (AllDifferent, a sum). Any finite-domain $n$-ary constraint can be turned into binary ones with auxiliary variables.
- By strength: **hard** constraints must hold; **soft** ones express preferences, with a cost if violated.

### Constraint graph
For binary CSPs: one node per variable, one arc per constraint. Its structure determines the difficulty:
- Independent components can be solved separately. With $n/c$ components of $c$ variables, the work falls from $O(d^n)$ to $O(d^c\,n/c)$.
- A **tree-structured** CSP is solved in $O(nd^2)$: order the variables from the root, make each arc parent → child consistent from the leaves upwards, then assign from the root with no backtracking.
- If removing $c$ variables leaves a tree (a *cycle cutset*), the cost is $O(d^c\,(n-c)\,d^2)$.

In general CSPs are NP-complete: they include 3-colouring and 3-SAT.

### Why not ordinary search
As a [[Search Problem]]: the initial state is the empty assignment, an action assigns a value to an unassigned variable without conflicts, the goal is a complete assignment, and each step costs 1. Treated naively, the first level has $nd$ successors, the next $(n-1)d$, and so on: $n!\,d^n$ leaves for only $d^n$ assignments. Assignments **commute**, so it is enough to choose one variable per level, which leaves $d^n$. That is [[Backtracking Search]].

The other advantage is generality: the structure of the state (variables and constraints) allows heuristics and pruning that work for *any* CSP ([[CSP Ordering Heuristics]], [[Constraint Propagation]]).

### Relation to integer programming
A CSP with linear constraints is an [[Integer Programming]] feasibility problem. Integer programming prunes with bounds from linear relaxations; constraint programming prunes by reducing domains. The first is better with a strong objective, the second with logical constraints such as AllDifferent. See [[Binary Variable Modeling Techniques]].

## Examples
**Small CSP.** $X,Y,Z\in\{1,2\}$ with $X=Y$, $X\ne Z$, $Y>Z$. The only solution is $X=Y=2$, $Z=1$.

**Map colouring.** Regions $R_1,\dots,R_4$, three colours, and $R_1\ne R_2$, $R_1\ne R_3$, $R_2\ne R_3$, $R_2\ne R_4$. The triangle $R_1R_2R_3$ can be coloured in $3!=6$ ways and $R_4$ in 2, so there are 12 solutions.

**Zoo** (Ejercicio 7). Seven animals go into four enclosures in a row. Variables: the animals. Domains: $\{1,2,3,4\}$. Constraints:
- $\text{Tiger}=1$ (unary), $\text{Tiger}\ne\text{Bear}$, $\text{Tiger}\ne\text{Macaw}$, $\text{Raccoon}=\text{Boar}$;
- Wolf differs from every animal except Bear;
- Bear differs from Macaw, Raccoon and Boar;
- $\lvert\text{Deer}-\text{Tiger}\rvert\ge2$ and $\lvert\text{Deer}-\text{Bear}\rvert\ge2$.

By propagation, Tiger = 1 gives Deer ∈ {3,4} and Bear ∈ {2,3,4}; the distance between Deer and Bear leaves only Deer = 4, Bear = 2. There are 8 solutions, all with Tiger 1, Bear 2, Deer 4.

**CalcuDoku** (Actividad 5): a variable per cell, domain $\{1,\dots,N\}$, AllDifferent on each row and column, and one arithmetic constraint per cage.

## See also
[[Backtracking Search]], [[Constraint Propagation]], [[CSP Ordering Heuristics]], [[Look-Back Techniques]], [[Min-Conflicts]], [[Integer Programming]], [[Search Problem]]
