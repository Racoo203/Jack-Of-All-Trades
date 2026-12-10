---
title: "Conformal Mapping"
domain: "Mathematical Foundations"
course: "Complex Analysis"
course_name: "Mathematical Methods for Physics"
unit: "Complex Functions"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Unit 2 contents (transformación conforme); F1009 situación problema (least-squares conformal brain mapping)"
tags: [complex-analysis, conformal-maps]
---
## Definition
A map $f:U\to\mathbb{C}$ is **conformal** at $z_0$ if it preserves the angle (size and orientation) between any two curves through $z_0$. A [[Holomorphic Function]] is conformal at every point where $f'(z_0)\neq0$.
*Reason.* If $\gamma(0)=z_0$, then $(f\circ\gamma)'(0)=f'(z_0)\gamma'(0)$. Every tangent vector is multiplied by the same complex number $f'(z_0)=\lvert f'(z_0)\rvert e^{i\alpha}$: all directions are rotated by $\alpha$ and scaled by $\lvert f'(z_0)\rvert$, so angles between curves are unchanged. At a critical point ($f'(z_0)=0$, first nonzero derivative of order $k$), angles are multiplied by $k$ ($z^2$ doubles angles at $0$).

## Properties
### Standard maps
- **Linear** $az+b$: rotation, scaling, translation.
- **Inversion** $1/z$: maps circles and lines to circles and lines.
- **Möbius transformations** $\frac{az+b}{cz+d}$ ($ad-bc\neq0$): compositions of the above. They map generalized circles to generalized circles, and any three points can be sent to any three points. Example: $\frac{z-i}{z+i}$ maps the upper half-plane onto the unit disc.
- **Powers** $z^n$: open a wedge of angle $\pi/n$ to a half-plane. **Exponential** $e^z$: maps the strip $0<\operatorname{Im}z<\pi$ onto the upper half-plane. Branches of **log** do the reverse ([[Complex Exponential and Logarithm]]).

### Riemann mapping theorem
Every simply connected open proper subset of $\mathbb{C}$ is conformally equivalent to the unit disc (by a holomorphic bijection). Existence only: finding the map is the hard part.

### Harmonic functions transfer
If $\phi$ is harmonic and $f$ holomorphic, then $\phi\circ f$ is harmonic. So a Laplace problem (steady heat, electrostatic potential, ideal fluid flow) on a complicated domain can be mapped to a disc or half-plane, solved there, and mapped back. This is the classical physics use the course had in mind.

### Discrete conformal maps (the course's problem situation)
Surfaces in $\mathbb{R}^3$ (a cortical surface mesh) can be flattened to the plane with minimal angle distortion. **Least-squares conformal mapping** minimises the squared violation of the Cauchy–Riemann equations over the triangles of the mesh. With a couple of points pinned to remove the trivial similarity freedom, this is a sparse linear least-squares problem ([[Orthogonal Projection|normal equations]]). An exactly conformal flattening is generally impossible, because Gaussian curvature must be distorted somewhere. The least-squares version spreads the area distortion while keeping angles nearly right, which is why it suits brain mapping and texture mapping.
<!-- ADDED: canonical, not in source notes -->

## Examples
$f(z)=z^2$ maps the first quadrant onto the upper half-plane. At $z_0=1+i$, $f'(z_0)=2+2i=2\sqrt2e^{i\pi/4}$: a local rotation by $45°$ and scaling by $2\sqrt2$. The grid lines $x=1$ and $y=1$ meet at $90°$, and so do their images, the parabolas $u=1-\frac{v^2}{4}$ and $u=\frac{v^2}{4}-1$, at $f(1+i)=2i$.

## See also
[[Holomorphic Function]], [[Complex Exponential and Logarithm]], [[Complex Numbers]], [[Orthogonal Projection]]
