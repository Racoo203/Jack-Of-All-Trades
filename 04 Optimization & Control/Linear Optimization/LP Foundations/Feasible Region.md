---
title: "Feasible Region"
domain: "Optimization & Control"
course: "Linear Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Tema 3. El método gráfico y el método simplex"
unit: "LP Foundations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Sesión 09 (Método gráfico); Quiz Región factible y método gráfico"
tags: [deterministic-optimization, linear-programming, convexity]
---
## Definition
The **feasible region** (feasible set) of an optimization problem is the set of points that satisfy all of its constraints. A point in it is a **feasible solution**, and the problem is **infeasible** if the region is empty. A feasible point that attains the best objective value is an **optimal solution**.

For a [[Linear Programming|linear program]] the feasible region $P=\{x:Ax\le b,\ x\ge0\}$ is a **polyhedron**: an intersection of finitely many closed half-spaces. It is a closed [[Convex Set]], and it may be bounded (a polytope) or unbounded.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Vertices
An **extreme point** (vertex, corner point) of $P$ is a point that is not a strict convex combination of two other points of $P$. Algebraically, in the standard form $Ax=b$, $x\ge0$ with $A$ of full row rank $m$, the extreme points are exactly the **basic feasible solutions**: choose $m$ linearly independent columns $B$, set the other variables to $0$, solve $x_B=B^{-1}b$, and require $x_B\ge0$. A polyhedron has finitely many vertices (at most $\binom nm$), and one that contains no line has at least one.

<!-- ADDED: canonical, not in course sources -->
### Fundamental theorem of linear programming
If an LP in standard form has an optimal solution, it has an optimal basic feasible solution, i.e. an optimal vertex.
*Sketch.* Take an optimal $x$ with the fewest positive entries. If its positive columns were linearly dependent, $Ad=0$ for some $d\ne0$ supported on them. Moving along $\pm d$ keeps $Ax=b$, and the objective must be constant along $d$ (otherwise one direction improves on an optimum). Moving until a positive entry hits $0$ gives an optimal point with fewer positive entries, a contradiction. So the positive columns are independent, which means $x$ is basic.

### The graphical method (two variables)
1. Draw each constraint's boundary line and shade the side that satisfies it; the intersection is the feasible region.
2. Draw an objective contour $c^Tx=k$ and slide it in the improving direction (along $c$ for a max).
3. The last contour that still touches the region gives the optimum; read the vertex as the intersection of two **active** (binding) constraints.

Special cases show up clearly in the picture:
- **Alternative optima:** the objective contours are parallel to an edge of the region.
- **Unbounded:** the region is unbounded in an improving direction.
- **Infeasible:** the shaded half-planes do not intersect.
- **Redundant constraint:** removing it does not change the region.
- **Degenerate vertex:** more than two constraints pass through it.

<!-- ADDED: canonical, not in course sources -->
### Beyond LP
In nonlinear programming the feasible region need not be convex or polyhedral. Convexity of the region together with a convex objective is what makes local optima global (see [[Convex Set]], [[Nonlinear Programming Problem]]).

## Examples
For the car and van problem in [[Linear Programming]] ($x_1\le300$, $x_2\le200$, $2x_1+3x_2\le900$, $x\ge0$) the vertices and profits $3000x_1+4000x_2$ are:

| Vertex | Active constraints | Profit |
|---|---|---|
| $(0,0)$ | $x_1=0$, $x_2=0$ | 0 |
| $(300,0)$ | $x_1=300$, $x_2=0$ | 900,000 |
| $(300,100)$ | $x_1=300$, shop hours | 1,300,000 |
| $(150,200)$ | $x_2=200$, shop hours | 1,250,000 |
| $(0,200)$ | $x_1=0$, $x_2=200$ | 800,000 |

The optimum is $(300,100)$. Shop hours and the car limit are binding, and the van limit has slack $100$.

## See also
[[Linear Programming]], [[Convex Set]], [[Simplex Method]], [[Nonlinear Programming Problem]], [[Farkas' Lemma]]
