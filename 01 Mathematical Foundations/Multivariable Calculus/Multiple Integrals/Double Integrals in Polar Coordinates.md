---
title: "Double Integrals in Polar Coordinates"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
unit: "Multiple Integrals"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [multivariable-calculus, multiple-integrals, polar-coordinates]
---
## Definition
If $f$ is continuous on the polar region $D=\{(r,\theta):\alpha\le\theta\le\beta,\ h_1(\theta)\le r\le h_2(\theta)\}$ with $0\le\beta-\alpha\le2\pi$, then
$$\iint_D f(x,y)\,dA=\int_\alpha^\beta\!\!\int_{h_1(\theta)}^{h_2(\theta)}f(r\cos\theta,r\sin\theta)\,r\,dr\,d\theta .$$
The extra factor $r$ is the area element: $dA=r\,dr\,d\theta$.

## Properties
### Where the factor $r$ comes from
A **polar rectangle** $r_{i-1}\le r\le r_i$, $\theta_{j-1}\le\theta\le\theta_j$ is the difference of two circular sectors, with area
$$\tfrac12r_i^2\Delta\theta-\tfrac12r_{i-1}^2\Delta\theta=\tfrac12(r_i+r_{i-1})(r_i-r_{i-1})\Delta\theta=r_i^*\,\Delta r\,\Delta\theta,$$
where $r_i^*$ is the midpoint radius. Riemann sums over polar rectangles therefore carry the weight $r$. Equivalently, $r=\left\lvert\det\frac{\partial(x,y)}{\partial(r,\theta)}\right\rvert$ is the Jacobian of the change of variables (see [[Curvilinear Coordinates]]).

### When to switch
Use polar coordinates when the region is a disk, an annulus, a sector or a [[Polar Curve]], or when the integrand involves $x^2+y^2$. The area of a polar region is $\int_\alpha^\beta\!\int_0^{h(\theta)}r\,dr\,d\theta=\tfrac12\int_\alpha^\beta h(\theta)^2d\theta$, which recovers the formula in [[Polar Curve]].

## Examples
**Volume under a paraboloid.** The solid under $z=1-x^2-y^2$ and above the plane $z=0$ sits over the unit disk:
$$V=\int_0^{2\pi}\!\!\int_0^1(1-r^2)\,r\,dr\,d\theta=2\pi\left(\tfrac12-\tfrac14\right)=\frac\pi2 .$$

**Gaussian integral.** Let $I=\int_{-\infty}^\infty e^{-x^2}dx$, an [[Improper Integral]] that converges by comparison with $e^{-\lvert x\rvert+1}$. By [[Fubini's Theorem]] (Tonelli, since the integrand is positive),
$$I^2=\iint_{\mathbb R^2}e^{-(x^2+y^2)}\,dA=\int_0^{2\pi}\!\!\int_0^\infty e^{-r^2}r\,dr\,d\theta=2\pi\cdot\frac12=\pi,$$
so $I=\sqrt\pi$. This is the normalizing constant of the [[Normal distribution]], and it gives $\Gamma(\tfrac12)=\sqrt\pi$ ([[Gamma Function]]).

## See also
[[Double Integral]], [[Polar Curve]], [[Curvilinear Coordinates]], [[Triple Integral]], [[Improper Integral]], [[Normal distribution]]
