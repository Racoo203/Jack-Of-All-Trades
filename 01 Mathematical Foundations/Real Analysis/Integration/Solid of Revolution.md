---
title: "Solid of Revolution"
domain: "Mathematical Foundations"
course: "Real Analysis"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Project stage 3, volumen del vaso"
unit: "Integration"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B project decks (diseno de vasos: contorno, volumen, costo)"
tags: [computational-mathematics, real-analysis, calculus, integration]
---
## Definition
A **solid of revolution** is obtained by rotating a plane region around a line, the **axis**. For the region under $y=f(x)\ge0$, $a\le x\le b$, rotated around the $x$ axis, with $f$ continuous,
$$
V=\pi\int_a^bf(x)^2\,dx .
$$

## Properties
### Disks
*Derivation.* The cut at $x$ is a disk of radius $f(x)$ and area $\pi f(x)^2$. On $[x_i,x_{i+1}]$ the solid contains the cylinder with the smallest radius and is contained in the one with the largest. So the volume is between the lower and upper sums of $\pi f^2$, and both go to the integral. $\blacksquare$

It is a case of $V=\int A(x)\,dx$, volume by sections.

### Washers
If the region is between $f\ge g\ge0$, each section is a disk with a hole:
$$
V=\pi\int_a^b\big(f(x)^2-g(x)^2\big)\,dx .
$$
It is not $\pi\int(f-g)^2$. That is the classic mistake.

### Shells
For the region under $f\geq0$ with $0\le a\le x\le b$, rotated around the $y$ axis,
$$
V=2\pi\int_a^bx\,f(x)\,dx,
$$
adding cylindrical shells of radius $x$, height $f(x)$ and thickness $dx$. It avoids solving for $x$ as a function of $y$.

### Area of the surface
$$
S=2\pi\int_a^bf(x)\sqrt{1+f'(x)^2}\,dx,
$$
for $f$ with a continuous derivative. The factor $\sqrt{1+f'^2}$ is the length of the arc, and cannot be omitted: with $2\pi\int f\,dx$ a cone would have the wrong area.

### Theorem of Pappus
<!-- ADDED: canonical, not in source notes -->
$V=2\pi\bar r\cdot(\text{area of the region})$, with $\bar r$ the distance from its centroid to the axis, if the axis does not cross the region. Shells are the reason: $2\pi\int x\,dA=2\pi\bar r\,A$. A torus has $V=2\pi R\cdot\pi r^2$.

## Examples
**Sphere.** $f(x)=\sqrt{r^2-x^2}$ on $[-r,r]$: $V=\pi\int_{-r}^r(r^2-x^2)\,dx=\frac43\pi r^3$.

**The glass of the project.** The axis is vertical and $x$ is the height in cm. The outside has radius $2.5+0.1x$ for $0\le x\le12$. The inside has radius $2.2+0.1x$ for $1\le x\le12$: walls of 3 mm (measured horizontally) and a base of 1 cm.
$$
V_{\text{out}}=\pi\int_0^{12}(2.5+0.1x)^2dx=366.81,\qquad
V_{\text{in}}=\pi\int_1^{12}(2.2+0.1x)^2dx=284.18 .
$$
- **Capacity**: $284$ cm³, that is, $284$ ml up to the edge.
- **Glass**: $366.81-284.18=82.63$ cm³.
- **Mass**: with a density of 2.5 g/cm³ (typical of common glass), $82.63\times2.5\approx207$ g. Multiply by the price per gram for the cost of the material.

If the contour was measured as points, first interpolate ([[Polynomial Interpolation]]) and then integrate ([[Numerical Integration]]).

## See also
[[Numerical Integration]], [[Polynomial Interpolation]], [[Double Integral]], [[Improper Integral]]
