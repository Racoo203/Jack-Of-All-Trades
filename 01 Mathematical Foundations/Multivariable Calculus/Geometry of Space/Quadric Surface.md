---
title: "Quadric Surface"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
course_unit: "Semana 2 - Funciones de varias variables"
unit: "Geometry of Space"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1029 Semana 2, Actividad 2 (tabla de cuádricas)"
tags: [multivariable-calculus, analytic-geometry, quadrics]
---
## Definition
A **quadric surface** is the zero set of a second-degree polynomial in $x,y,z$:
$$Ax^2+By^2+Cz^2+Dxy+Exz+Fyz+Gx+Hy+Iz+J=0 .$$
By a rotation and a translation of axes, every non-degenerate quadric takes one of the standard forms below (the cylinders and degenerate cases are left aside). The tool for sketching them is **traces**: the curves cut by the planes $x=k$, $y=k$ or $z=k$, each of which is a conic.

| Surface | Standard equation | Traces |
|---|---|---|
| Ellipsoid | $\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c^2}=1$ | all ellipses; sphere if $a=b=c$ |
| Elliptic cone | $\frac{z^2}{c^2}=\frac{x^2}{a^2}+\frac{y^2}{b^2}$ | horizontal: ellipses; $x=k$ or $y=k$: hyperbolas if $k\neq0$, a pair of lines if $k=0$ |
| Elliptic paraboloid | $\frac zc=\frac{x^2}{a^2}+\frac{y^2}{b^2}$ | horizontal: ellipses (circles if $a=b$); vertical: parabolas |
| Hyperbolic paraboloid | $\frac zc=\frac{y^2}{b^2}-\frac{x^2}{a^2}$ | horizontal: hyperbolas; vertical: parabolas (saddle) |
| Hyperboloid of one sheet | $\frac{x^2}{a^2}+\frac{y^2}{b^2}-\frac{z^2}{c^2}=1$ | horizontal: ellipses; vertical: hyperbolas |
| Hyperboloid of two sheets | $-\frac{x^2}{a^2}-\frac{y^2}{b^2}+\frac{z^2}{c^2}=1$ | $z=k$: ellipses if $\lvert k\rvert>c$, a point if $\lvert k\rvert=c$, empty if $\lvert k\rvert<c$; vertical: hyperbolas |
<!-- CORRECTED: the course's quadric table said the horizontal traces of the two-sheet hyperboloid are ellipses "si z > c ó z < c"; it must be z > c or z < -c, since for -c < z < c the right side z^2/c^2 - 1 is negative and there are no points. -->

In each hyperboloid the axis of symmetry is the variable with the odd sign (the negative term for one sheet, the positive term for two sheets). Two minus signs mean two sheets. For the paraboloids, the axis is the variable that appears to the first power.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Reduction by completing the square
If there are no cross terms ($D=E=F=0$), completing the square in each variable translates the surface to a standard form centred at the new origin. Linear terms in a variable that has no square term instead produce a paraboloid with that variable as its axis.

<!-- ADDED: canonical, not in course sources -->
### Reduction by diagonalization
Write the quadratic part as $\mathbf x^T M\mathbf x$ with $M$ symmetric (off-diagonal entries $D/2$, $E/2$, $F/2$). By the [[Spectral Theorem]] there is a rotation $\mathbf x=Q\mathbf u$ with $Q^TMQ=\operatorname{diag}(\lambda_1,\lambda_2,\lambda_3)$, which removes the cross terms. For a central quadric $\mathbf x^TM\mathbf x=1$: all $\lambda_i>0$ gives an ellipsoid; two positive and one negative gives a one-sheet hyperboloid; one positive and two negative gives two sheets; none positive gives the empty set. This is the same sign pattern used in [[Definiteness of Quadratic Forms]].

<!-- ADDED: canonical, not in course sources -->
### Graphs and level sets
The paraboloids are graphs $z=f(x,y)$ of quadratic functions, so they are the local model of a function near a critical point: an elliptic paraboloid near a minimum or maximum, and a hyperbolic paraboloid near a saddle point (see [[Hessian Matrix]]). The ellipsoids and hyperboloids are level surfaces of quadratic functions of three variables (see [[Function of Several Variables]]).

<!-- ADDED: canonical, not in course sources -->
## Examples
**Completing the square.** $x^2+2z^2-6x-y+10=0$ becomes $(x-3)^2+2z^2-y+1=0$, i.e. $y-1=(x-3)^2+2z^2$: an elliptic paraboloid with vertex $(3,1,0)$, opening along the positive $y$-axis. The traces $y=k>1$ are ellipses and the traces $x=3$ and $z=0$ are parabolas.

**Rotating away a cross term.** $z=2xy$. The rotation $x=\frac{u-v}{\sqrt2}$, $y=\frac{u+v}{\sqrt2}$ gives $2xy=u^2-v^2$, so $z=u^2-v^2$ is a hyperbolic paraboloid with its parabolas along the diagonals $y=\pm x$. The matrix $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ has eigenvalues $\pm1$, confirming the saddle.

## See also
[[Lines and Planes in Space]], [[Function of Several Variables]], [[Spectral Theorem]], [[Definiteness of Quadratic Forms]], [[Hessian Matrix]]
