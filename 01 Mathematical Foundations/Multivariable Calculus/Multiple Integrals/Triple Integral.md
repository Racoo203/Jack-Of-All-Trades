---
title: "Triple Integral"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
unit: "Multiple Integrals"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [multivariable-calculus, multiple-integrals]
---
## Definition
For $f$ bounded on a box $B=[a,b]\times[c,d]\times[r,s]$, the **triple integral** $\iiint_Bf\,dV$ is the limit of Riemann sums $\sum f(x^*_{ijk},y^*_{ijk},z^*_{ijk})\,\Delta V_{ijk}$, exactly as for the [[Double Integral]]. For a bounded solid $E$, extend $f$ by zero. Continuous functions are integrable, and [[Fubini's Theorem]] turns the integral into iterated integrals in any of the six orders.

A solid is **type 1** if $E=\{(x,y)\in D,\ u_1(x,y)\le z\le u_2(x,y)\}$, and then
$$\iiint_Ef\,dV=\iint_D\left[\int_{u_1(x,y)}^{u_2(x,y)}f\,dz\right]dA .$$
Types 2 and 3 project onto the $yz$- and $xz$-planes instead.

## Properties
### Volume and mass
$\iiint_E1\,dV=\operatorname{Vol}(E)$. With a density $\rho$, $\iiint_E\rho\,dV$ is the mass (see [[Center of Mass and Moments]]).

### Cylindrical coordinates
With $x=r\cos\theta$, $y=r\sin\theta$, $z=z$, the volume element is $dV=r\,dz\,dr\,d\theta$:
$$\iiint_Ef\,dV=\int_\alpha^\beta\!\!\int_{h_1(\theta)}^{h_2(\theta)}\!\!\int_{u_1}^{u_2}f(r\cos\theta,r\sin\theta,z)\,r\,dz\,dr\,d\theta .$$
Use them when $E$ has an axis of symmetry.

### Spherical coordinates
With $x=\rho\sin\phi\cos\theta$, $y=\rho\sin\phi\sin\theta$, $z=\rho\cos\phi$ ($\rho\ge0$, $0\le\phi\le\pi$ measured from the positive $z$-axis, $0\le\theta<2\pi$), the volume element is
$$dV=\rho^2\sin\phi\,d\rho\,d\theta\,d\phi .$$
A spherical wedge is approximately a box with edges $\Delta\rho$, $\rho\,\Delta\phi$ and $\rho\sin\phi\,\Delta\theta$. Equivalently, $\rho^2\sin\phi$ is the Jacobian determinant (see [[Curvilinear Coordinates]]). Use them for balls, cones $\phi=c$ and integrands in $x^2+y^2+z^2$.

> [!warning] Convention
> This is the mathematics convention. Physics texts, and Mathematica's `FromSphericalCoordinates`, swap the names: $\theta$ is the polar angle and $\varphi$ the azimuth. The element is $r^2\sin\theta\,dr\,d\theta\,d\varphi$ there.

## Examples
**Ball.** $\displaystyle\operatorname{Vol}=\int_0^{2\pi}\!\!\int_0^{\pi}\!\!\int_0^a\rho^2\sin\phi\,d\rho\,d\phi\,d\theta=2\pi\cdot2\cdot\frac{a^3}{3}=\frac43\pi a^3 .$

**Ice-cream cone.** The solid above the cone $z=\sqrt{x^2+y^2}$ ($\phi=\pi/4$) and inside the sphere $x^2+y^2+z^2=z$ ($\rho=\cos\phi$):
$$V=\int_0^{2\pi}\!\!\int_0^{\pi/4}\!\!\int_0^{\cos\phi}\rho^2\sin\phi\,d\rho\,d\phi\,d\theta=\frac{2\pi}{3}\int_0^{\pi/4}\cos^3\phi\sin\phi\,d\phi=\frac{2\pi}{3}\cdot\frac{3}{16}=\frac\pi8 .$$

**Cylindrical.** For $E=\{x^2+y^2\le1,\ 0\le z\le4\}$: $\displaystyle\iiint_E\sqrt{x^2+y^2}\,dV=\int_0^{2\pi}\!\!\int_0^1\!\!\int_0^4r\cdot r\,dz\,dr\,d\theta=\frac{8\pi}{3}$.

## See also
[[Double Integral]], [[Fubini's Theorem]], [[Curvilinear Coordinates]], [[Center of Mass and Moments]], [[Divergence Theorem]]
