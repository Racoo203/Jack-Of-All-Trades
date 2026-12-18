---
title: "Phase Plane"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "MA1002B"
course_name: "Modeling Systems with Differential Equations"
course_unit: "Módulo 3 - Sistemas autónomos y estabilidad"
unit: "Autonomous Systems and Stability"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1002B ma1002b-21 Sistemas autónomos, Análisis cualitativo de los sistemas de ED (slides); F1010 Método de Euler y análisis cualitativo (Canvas page); Zill & Cullen §10.1"
tags: [differential-equations, dynamical-systems, stability]
---
## Definition
A system is **autonomous** if the independent variable does not appear on the right-hand side: $\mathbf X'=\mathbf g(\mathbf X)$. A **plane autonomous system** is
$$x'=P(x,y),\qquad y'=Q(x,y).$$
The vector field $\mathbf V(x,y)=(P,Q)$ is its **direction field**: a solution $\mathbf X(t)=(x(t),y(t))$ is the path of a particle released at $\mathbf X(0)=(x_0,y_0)$ that always moves with velocity $\mathbf V$. The $xy$-plane is the **phase plane**; the solution curves are **trajectories** (orbits), and a drawing of representative trajectories is a **phase portrait**. A **critical point** (equilibrium, stationary point) is a point with $P=Q=0$.

## Properties
### Types of solutions
If $P,Q$ and their first partial derivatives are continuous on a region $R$, through each point passes exactly one solution, and it is one of three kinds:
1. a **constant solution** $\mathbf X(t)\equiv\mathbf X_0$ (a critical point);
2. an **arc**: a trajectory that never crosses itself;
3. a **periodic solution (cycle)**: $\mathbf X(t+T)=\mathbf X(t)$, a closed curve.
Because of uniqueness, trajectories never cross, and a non-constant trajectory cannot reach a critical point in finite time.

<!-- ADDED: canonical, not in course sources -->
### Autonomy means time-shift invariance
If $\mathbf X(t)$ is a solution so is $\mathbf X(t+c)$: the trajectory depends only on the starting point, not the starting time. That is why the portrait can be drawn in the plane without a time axis.

### Second-order equations
$x''=f(x,x')$ becomes the plane system $x'=y$, $y'=f(x,y)$; its phase plane is position versus velocity (the "graph in three planes" of the course: $t$–$x$, $t$–$y$ and $x$–$y$).

### Polar coordinates
Some nonlinear systems become solvable in polar form, using $rr'=xx'+yy'$ and $r^2\theta'=xy'-yx'$. E.g. $x'=-y+x(1-r^2)$, $y'=x+y(1-r^2)$ gives $r'=r(1-r^2)$, $\theta'=1$: every non-zero trajectory spirals onto the **limit cycle** $r=1$.

### Reading stability from the portrait
Near a critical point trajectories may approach (attractor), leave (repeller), circle (centre) or mix (saddle). Formal definitions are in [[Stability of Critical Points]]; for linear systems the picture is classified by the [[Trace-Determinant Plane]], and for nonlinear ones locally by [[Linearization]].

## Examples
The [[Lotka-Volterra Predator-Prey Model]] has critical points $(0,0)$ (saddle) and an interior point surrounded by closed orbits. The undamped pendulum $\theta''+\sin\theta=0$ has centres at $(2k\pi,0)$ and saddles at $((2k+1)\pi,0)$.

## See also
[[Stability of Critical Points]], [[Trace-Determinant Plane]], [[Linearization]], [[Linear Systems of ODEs]], [[Lotka-Volterra Predator-Prey Model]], [[Euler's Method]]
