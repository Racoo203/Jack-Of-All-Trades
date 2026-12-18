---
title: "Lines and Planes in Space"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
course_unit: "Semana 1 - Ecuaciones paramétricas y coordenadas polares"
unit: "Geometry of Space"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "MA1029 Semana 1, Actividad 4 (ecuación de la recta y del plano)"
tags: [multivariable-calculus, analytic-geometry]
---
## Definition
**Line.** The line through $P_0$ (position vector $\mathbf r_0$) with direction $\mathbf v=\langle a,b,c\rangle\neq\mathbf 0$ is
$$\mathbf r(t)=\mathbf r_0+t\mathbf v,\qquad\text{i.e.}\quad x=x_0+at,\;y=y_0+bt,\;z=z_0+ct,\quad t\in\mathbb R .$$
If $a,b,c\neq0$, eliminating $t$ gives the **symmetric equations** $\frac{x-x_0}{a}=\frac{y-y_0}{b}=\frac{z-z_0}{c}$. The segment from $\mathbf r_0$ to $\mathbf r_1$ is $(1-t)\mathbf r_0+t\mathbf r_1$, $0\le t\le1$.

**Plane.** The plane through $P_0$ with **normal vector** $\mathbf n=\langle a,b,c\rangle\neq\mathbf 0$ is the set of $P$ with $\mathbf n\cdot\overrightarrow{P_0P}=0$:
$$a(x-x_0)+b(y-y_0)+c(z-z_0)=0\iff ax+by+cz=d,\quad d=\mathbf n\cdot\mathbf r_0 .$$

## Properties
### Relative positions
- Two lines are parallel iff their directions are parallel. Non-parallel lines either meet (solve for $t,s$) or are **skew**.
- Two planes are parallel iff their normals are parallel. Otherwise they meet in a line with direction $\mathbf n_1\times\mathbf n_2$, and the angle between them is the angle between the normals: $\cos\theta=\frac{\lvert\mathbf n_1\cdot\mathbf n_2\rvert}{\lVert\mathbf n_1\rVert\lVert\mathbf n_2\rVert}$.
- A line is parallel to a plane iff $\mathbf v\cdot\mathbf n=0$.

### Plane through three points
For non-collinear $P,Q,R$, the vector $\mathbf n=\overrightarrow{PQ}\times\overrightarrow{PR}$ is orthogonal to both edge vectors (see [[Cross Product]]), so it is a normal of the plane through them.

### Distance from a point to a plane
For $P_1=(x_1,y_1,z_1)$ and the plane $ax+by+cz=d$,
$$D=\frac{\lvert ax_1+by_1+cz_1-d\rvert}{\sqrt{a^2+b^2+c^2}} .$$
*Proof.* Take any point $P_0$ of the plane. The distance is the length of the scalar projection of $\overrightarrow{P_0P_1}$ on $\mathbf n$, which is $\lvert\mathbf n\cdot(\mathbf r_1-\mathbf r_0)\rvert/\lVert\mathbf n\rVert=\lvert\mathbf n\cdot\mathbf r_1-d\rvert/\lVert\mathbf n\rVert$ (see [[Dot Product]]).

### Distances involving lines
- From $P_1$ to the line $\mathbf r_0+t\mathbf v$: $D=\dfrac{\lVert(\mathbf r_1-\mathbf r_0)\times\mathbf v\rVert}{\lVert\mathbf v\rVert}$. The numerator is the area of the parallelogram on $\mathbf r_1-\mathbf r_0$ and $\mathbf v$, and the distance is its height over the base $\lVert\mathbf v\rVert$.
- Between skew lines $\mathbf r_1+t\mathbf v_1$ and $\mathbf r_2+s\mathbf v_2$: $D=\dfrac{\lvert(\mathbf r_2-\mathbf r_1)\cdot(\mathbf v_1\times\mathbf v_2)\rvert}{\lVert\mathbf v_1\times\mathbf v_2\rVert}$. This is the projection on the common normal, equivalently the distance between the two parallel planes that contain them.

### Tangent planes
The tangent plane to a graph $z=f(x,y)$ or a level surface $F(x,y,z)=k$ is the plane with normal $\langle f_x,f_y,-1\rangle$ or $\nabla F$; see [[Tangent Plane and Linear Approximation]].

## Examples
Plane through $P(1,0,0)$, $Q(0,2,0)$, $R(0,0,3)$: $\overrightarrow{PQ}=\langle-1,2,0\rangle$ and $\overrightarrow{PR}=\langle-1,0,3\rangle$, so $\mathbf n=\langle6,3,2\rangle$ and the plane is $6x+3y+2z=6$, i.e. $\frac x1+\frac y2+\frac z3=1$ (intercept form). Its distance from the origin is $6/\sqrt{49}=6/7$.

The line through $P$ and $Q$ is $x=1-t$, $y=2t$, $z=0$. It meets the plane $x+y+z=4$ where $1-t+2t=4$, i.e. $t=3$, at $(-2,6,0)$.

## See also
[[Dot Product]], [[Cross Product]], [[Quadric Surface]], [[Tangent Plane and Linear Approximation]], [[Orthogonal Projection]]
