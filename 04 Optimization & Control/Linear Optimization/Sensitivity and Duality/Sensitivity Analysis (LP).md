---
title: "Sensitivity Analysis (LP)"
domain: "Optimization & Control"
course: "Linear Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Tema 4. Análisis de sensibilidad y teoría de la dualidad"
unit: "Sensitivity and Duality"
level: BSc
status: seeding
confidence: 0
source: mixed
source_ref: "MA2001B Análisis de sensibilidad slides (Semana 3, Clases 1-4); Tema 6 Dualidad (regla del 100%, nueva actividad/restricción); OM Sensitivity notes"
tags: [deterministic-optimization, linear-programming, sensitivity-analysis]
---
## Definition
**Sensitivity (post-optimal) analysis** studies how the optimal solution and the optimal value $z^*$ of an LP respond to changes in its data. It answers questions without re-solving, as long as the **optimal basis** stays the same. The four standard quantities:
- **Shadow price** $y_i$ of constraint $i$: the rate of change of $z^*$ per unit increase of the right-hand side $b_i$, other data fixed. It equals the optimal dual variable (see [[LP Duality]]).
- **RHS ranging (feasibility interval):** the interval of $b_i$ over which the current basis stays feasible, so that $y_i$ stays valid. It is reported as allowable increase and decrease.
- **Objective coefficient ranging (optimality interval):** the interval of $c_j$ over which the current solution stays optimal. Inside it $x^*$ does not change; only $z^*$ does.
- **Reduced cost** of a variable: the rate at which $z^*$ changes if a variable that is at zero is forced into the solution. Equivalently, it is how much its objective coefficient must improve before it becomes worth producing.

## Properties
### Changing a right-hand side
With optimal basis $B$, $x_B=B^{-1}b$, and $z^*=y^Tb$ with $y^T=c_B^TB^{-1}$. If $b_i\to b_i+\Delta$, then $x_B\to B^{-1}b+\Delta\,B^{-1}e_i$, and the basis stays optimal while this stays $\ge0$. That condition gives the feasibility interval. Inside it, $z^*$ changes by exactly $y_i\Delta$. Graphically, the constraint line moves parallel to itself and the optimal vertex slides along the other binding constraints until it hits a new one.
- A **non-binding** constraint (positive slack) has shadow price $0$.
- In a max problem, a $\le$ constraint has $y_i\ge0$ and a $\ge$ constraint has $y_i\le0$.
- The shadow price is the most one should pay for an extra unit of the resource. If the resource is already paid for in $c$, it is the premium above its current cost.

### Changing an objective coefficient
Changing $c_j$ never affects feasibility, only the reduced costs.
- **Nonbasic $x_j$:** only $\bar c_j$ changes. The solution stays optimal until $\bar c_j$ reaches $0$, so (in a max problem) the allowable increase of $c_j$ is its reduced cost.
- **Basic $x_j$:** every $\bar c_k=y^Ta_k-c_k$ moves. The range is found by requiring all of them to stay $\ge0$.

In two variables, $x^*$ stays optimal while the slope of the objective contour stays between the slopes of the two binding constraints.

### The 100% rule
For simultaneous changes, add up each change as a fraction of its allowable increase or decrease in that direction. If the total is $\le100\%$, the conclusion still holds: shadow prices stay valid for RHS changes, and the solution stays optimal for objective changes. Above $100\%$ the rule says nothing; the conclusion may or may not hold.

### Structural changes
- **Adding a variable (new activity):** price it out with $\bar c_{new}=y^Ta_{new}-c_{new}$. It is worth introducing in a max problem only if $\bar c_{new}<0$; then pivot it in.
- **Adding a constraint:** if the current optimum satisfies it, nothing changes (it is redundant at the optimum). Otherwise append it to the optimal tableau and restore feasibility with the [[Dual Simplex Method]]. A new constraint can never improve $z^*$.
- **Changing $b$ outside its range:** the current basis becomes infeasible, but it is still dual feasible, so the dual simplex method re-optimizes from it.

### Reading solver reports
Excel Solver's Sensitivity Report and a GAMS listing give the same information under different names. Solver reports "shadow price", "allowable increase/decrease" and "reduced cost". GAMS reports the "marginal" of each equation (the shadow price) and of each variable (the reduced cost). Sign conventions differ between tools and between max and min problems: in a max problem written with $z_j-c_j$, an optimal solution has nonnegative reduced costs for the variables at zero.
<!-- UNVERIFIED: the course slide says a negative reduced cost in a max problem "indicates how much the objective improves by producing one unit". Under the z_j - c_j convention a negative value at an optimum is impossible for a variable at its lower bound, so this reading applies to the c_j - z_j sign convention (or to a variable at an upper bound). Check against the solver used in class. -->

## Examples
$\max 30x_1+20x_2$ subject to machine 1: $2x_1+x_2\le8$, and machine 2: $x_1+3x_2\le8$. The optimum is $x^*=(3.2,1.6)$, $z^*=128$, with both constraints binding. Solving the two equations in general gives $x_1=\frac{3b_1-b_2}{5}$ and $x_2=\frac{2b_2-b_1}{5}$, and $z^*=14b_1+2b_2$.
- **Shadow prices:** $y=(14,2)$, \$14 per extra hour on machine 1 and \$2 on machine 2. Machine 1 has priority. At \$10 per hour, buying more machine-1 time is worth it and buying machine-2 time is not.
- **Feasibility intervals** (the basis stays feasible while $x_1,x_2\ge0$): $\tfrac83\le b_1\le16$ and $4\le b_2\le24$.
- **Machine 1 at 13 h:** inside the range, so $z^*=128+14\cdot5=198$.
- **Machine 1 at 20 h:** outside the range. The basis changes to $x=(8,0)$, and $z^*=240$ (not $128+14\cdot12=296$).
- **Optimality intervals:** $\tfrac{20}{3}\le c_1\le40$ and $15\le c_2\le90$. These are the slopes at which the objective contour becomes parallel to one of the two binding constraints.

## See also
[[LP Duality]], [[Dual Simplex Method]], [[Revised Simplex Method]], [[Simplex Method]], [[Lagrange Multipliers]], [[Classic Linear Programming Models]]
