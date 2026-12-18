---
title: "Binary Variable Modeling Techniques"
domain: "Optimization & Control"
course: "Integer Programming"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Módulo 2. Algunas técnicas de modelación"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Algunas técnicas de modelación (Clases 1-4, Semana 2: decisiones binarias, condicionales, una u otra)"
tags: [deterministic-optimization, integer-programming, modeling]
---
## Definition
**Binary (0–1) variables** turn logical and combinatorial requirements into linear constraints, so that a model with yes/no decisions, conditions and fixed costs stays an [[Integer Programming|integer program]]. Each technique below pairs a verbal requirement with its linear encoding. $M$ denotes a constant large enough not to cut off any legitimate solution, ideally the smallest valid bound.

## Properties
### Selections
With $y_j\in\{0,1\}$ meaning "choose option $j$":

| Requirement | Constraint |
|---|---|
| at most $k$ of the options | $\sum_jy_j\le k$ |
| exactly one (mutually exclusive) | $\sum_jy_j=1$ |
| if $i$ then $j$ (contingent) | $y_i\le y_j$ |
| $i$ and $j$ not both | $y_i+y_j\le1$ |
| $i$ or $j$ (at least one) | $y_i+y_j\ge1$ |
| $i$ iff $j$ | $y_i=y_j$ |

### Linking a continuous level to a yes/no decision
If producing $x_j>0$ requires renting a machine or opening a plant ($y_j=1$), use $x_j\le M_jy_j$, where $M_j$ is an upper bound on $x_j$ (capacity, demand, or the largest value the other constraints allow). With a **fixed charge** $f_j$ in the objective, $\max\sum(p_jx_j-f_jy_j)$, the model will not pay $f_j$ unless it produces.

### Either–or constraints
To require that at least one of $g_1(x)\le0$, $g_2(x)\le0$ holds, introduce $z\in\{0,1\}$:
$$g_1(x)\le Mz,\qquad g_2(x)\le M(1-z).$$
More generally, to require $k$ of $m$ constraints $g_i(x)\le b_i$, use $g_i(x)\le b_i+M(1-z_i)$ with $\sum_iz_i=k$.

### If–then on constraints
"If $f(x)>0$ then $g(x)\ge0$" is encoded with $z\in\{0,1\}$ as
$$-g(x)\le Mz,\qquad f(x)\le M(1-z).$$
If $f(x)>0$, the second constraint forces $z=0$, and the first then forces $g(x)\ge0$.

### Semicontinuous variables (all or at least $L$)
"Either $x=0$ or $L\le x\le U$" (e.g. produce at least 1000 cars of a type or none): $Ly\le x\le Uy$ with $y\in\{0,1\}$.

### Choosing one of several right-hand sides or capacity sets
"Exactly one of $N$ plants is used, with capacities $b^{(1)},\dots,b^{(N)}$": $a^Tx\le\sum_kb^{(k)}y_k$ with $\sum_ky_k=1$. When the constraint rows themselves differ by plant, use one either–or constraint per plant: $a^{(k)T}x\le b^{(k)}+M(1-y_k)$.

<!-- ADDED: canonical, not in course sources -->
### Discrete values
"$x$ takes one of the values $v_1,\dots,v_K$": $x=\sum_kv_ky_k$ with $\sum_ky_k=1$.

### Redundant constraints as a tool
A constraint that does not change the feasible region for the given data can still be useful, for example as the inactive half of an either–or pair. But data changes can make it binding, so redundancy is a property of the data, not of the model.

<!-- ADDED: canonical, not in course sources -->
### Choosing $M$
Too large an $M$ weakens the LP relaxation and causes numerical trouble; too small cuts off valid solutions. Derive $M$ from the data, e.g. $x_j\le\min(\text{capacity},\text{demand})\cdot y_j$.

## Examples
**Contingent investments** (course example). For the four-investment knapsack in [[Integer Programming]], add: at most two investments, $x_1+x_2+x_3+x_4\le2$; if 2 then 1, $x_2\le x_1$; 2 excludes 4, $x_2+x_4\le1$. The best pair within budget $14$ is now $\{1,2\}$: cost $12$, NPV $38$.

**Warehouse location with fixed costs** (course example). Let $y_i=1$ if warehouse $i$ opens (fixed weekly cost $f_i$, capacity $100$), and $x_{ij}$ the units shipped to region $j$:
$$\min\sum_if_iy_i+\sum_{i,j}c_{ij}x_{ij}\quad\text{s.t.}\quad\sum_jx_{ij}\le100y_i,\quad\sum_ix_{ij}=d_j .$$
The logical rules become: "if New York then Los Angeles" is $y_{NY}\le y_{LA}$; "at most two" is $\sum_iy_i\le2$; "Atlanta or Los Angeles" is $y_{AT}+y_{LA}\ge1$.

## See also
[[Integer Programming]], [[Branch and Bound]], [[Knapsack Problem]], [[Classic Linear Programming Models]], [[Transportation Problem]]
