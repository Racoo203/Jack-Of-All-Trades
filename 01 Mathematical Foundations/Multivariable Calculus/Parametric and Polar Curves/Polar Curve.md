---
title: "Polar Curve"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
course_unit: "Semana 1 - Ecuaciones paramétricas y coordenadas polares"
unit: "Parametric and Polar Curves"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1029 Semana 1, Actividades 3–4 (polar plots; ToPolarCoordinates, FromSphericalCoordinates)"
tags: [multivariable-calculus, curves, polar-coordinates]
---
## Definition
**Polar coordinates** $(r,\theta)$ locate a point by its distance $r$ from the **pole** $O$ and the angle $\theta$ from the **polar axis** (positive $x$-axis):
$$x=r\cos\theta,\qquad y=r\sin\theta,\qquad r^2=x^2+y^2,\qquad \tan\theta=\frac yx,$$
with the quadrant of $\theta$ chosen from the signs of $x,y$. Representations are not unique: $(r,\theta)=(r,\theta+2k\pi)=(-r,\theta+\pi)$, and a negative $r$ means "go $|r|$ in the opposite direction".

A **polar curve** is the set of points with $r=f(\theta)$. It is the [[Parametric Curve]] $x=f(\theta)\cos\theta$, $y=f(\theta)\sin\theta$ with parameter $\theta$, which is how all its calculus is derived.

## Properties
### Symmetry tests
- If $f(-\theta)=f(\theta)$ (the equation is unchanged by $\theta\to-\theta$), the curve is symmetric about the polar axis.
- If the equation is unchanged by $\theta\to\pi-\theta$, it is symmetric about the line $\theta=\pi/2$.
- If it is unchanged by $r\to-r$ or by $\theta\to\theta+\pi$, it is symmetric about the pole.

Each test is **sufficient, not necessary**, because a point has several polar representations. The rose $r=\sin2\theta$ fails the first test ($f(-\theta)=-f(\theta)$), yet it is symmetric about the polar axis: the reflection $(f(\theta),-\theta)$ of a point equals $(-f(\theta),\pi-\theta)$, and $f(\pi-\theta)=-f(\theta)$, so it lies on the curve.

<!-- ADDED: canonical, not in course sources -->
### Tangent slope
From the parametric form with $x'=f'\cos\theta-f\sin\theta$ and $y'=f'\sin\theta+f\cos\theta$:
$$\frac{dy}{dx}=\frac{f'(\theta)\sin\theta+f(\theta)\cos\theta}{f'(\theta)\cos\theta-f(\theta)\sin\theta}.$$
At the pole ($f(\theta_0)=0$, $f'(\theta_0)\neq0$) this reduces to $\tan\theta_0$: the curve enters the pole along the ray $\theta=\theta_0$.

<!-- ADDED: canonical, not in course sources -->
### Area
If $f$ is continuous and $0\le b-a\le2\pi$, the region bounded by $r=f(\theta)\ge0$ and the rays $\theta=a,b$ has
$$A=\frac12\int_a^b f(\theta)^2\,d\theta.$$
*Derivation.* A thin wedge of angle $\Delta\theta$ is nearly a circular sector of radius $f(\theta_i^*)$, area $\tfrac12f(\theta_i^*)^2\Delta\theta$; summing and letting $\Delta\theta\to0$ gives the integral. The area between $r=f$ and $r=g$ (with $f\ge g\ge0$) is $\tfrac12\int(f^2-g^2)\,d\theta$. Find intersection points by solving $f(\theta)=g(\theta)$ **and** by checking the pole separately: two curves can both pass through the pole at different $\theta$.

<!-- ADDED: canonical, not in course sources -->
### Arc length
Since $x'^2+y'^2=f'^2+f^2$ (the cross terms cancel),
$$L=\int_a^b\sqrt{f(\theta)^2+f'(\theta)^2}\,d\theta.$$

### Standard curves
- $r=a$: circle; $\theta=c$: line through the pole; $r=2a\cos\theta$: circle of radius $a$ centred at $(a,0)$.
- $r=a\theta$: Archimedean spiral.
- $r=a(1\pm\cos\theta)$: cardioid; $r=a+b\cos\theta$: limaçon.
- $r=a\sin n\theta$ or $a\cos n\theta$: rose with $n$ petals if $n$ is odd and $2n$ if $n$ is even.

### Conversions in space
Cylindrical coordinates add $z$ to polar coordinates; spherical coordinates use $(\rho,\phi,\theta)$. Both, with their scale factors and Jacobians, are in [[Curvilinear Coordinates]]. Mathematica's `FromSphericalCoordinates[{r, θ, φ}]` uses the physics order ($\theta$ from the $z$-axis, $\varphi$ the azimuth): `{Sqrt[3], ArcTan[Sqrt[2]], Pi/4}` gives $(1,1,1)$, because $\sin\theta=\sqrt{2/3}$ and $\cos\theta=1/\sqrt3$.

## Examples
<!-- ADDED: canonical, not in course sources -->
**Cardioid $r=1+\cos\theta$.** Symmetric about the polar axis. Area $=\tfrac12\int_0^{2\pi}(1+\cos\theta)^2d\theta=\tfrac12(2\pi+0+\pi)=\tfrac{3\pi}{2}$. Length: $f^2+f'^2=2+2\cos\theta=4\cos^2(\theta/2)$, so $L=\int_0^{2\pi}2\lvert\cos(\theta/2)\rvert\,d\theta=8$.

**Course plots.** `ParametricPlot[{u Cos[u], u Sin[u]}, {u, 0, 4 Pi}]` is the spiral $r=\theta$ (two turns). `ParametricPlot[{Sin[12 u] Cos[u], Sin[12 u] Sin[u]}, {u, 0, 2 Pi}]` is the rose $r=\sin12\theta$, with $24$ petals since $12$ is even. `ToPolarCoordinates[{1, 1}]` returns $(\sqrt2,\pi/4)$.

## See also
[[Parametric Curve]], [[Curvilinear Coordinates]], [[Double Integrals in Polar Coordinates]], [[Complex Numbers]]
