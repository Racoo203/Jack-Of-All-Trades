---
title: "Extreme Value Theorem"
domain: "Mathematical Foundations"
course: "Real Analysis"
unit: "Continuity"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [real-analysis, continuity, optimization]
---
## Definition
**Extreme Value Theorem (Weierstrass).** If $f$ is continuous on a closed bounded interval $[a,b]$, then $f$ attains a maximum and a minimum on it: there are $c,d\in[a,b]$ with $f(c)\le f(x)\le f(d)$ for all $x\in[a,b]$.

**General form.** A continuous real-valued function on a non-empty compact set attains its maximum and minimum. Compact means closed and bounded in $\mathbb R^n$, and is the general notion in [[Compactness]].

## Properties
### Proof
*Bounded.* Suppose $f$ were unbounded above. Pick $x_n\in[a,b]$ with $f(x_n)>n$. By Bolzano–Weierstrass, a subsequence $x_{n_k}\to x\in[a,b]$, where closedness keeps the limit in the interval. Continuity gives $f(x_{n_k})\to f(x)$, a finite number, which contradicts $f(x_{n_k})>n_k$.

*Attained.* Let $M=\sup f$, finite by the first step. If $f(x)<M$ for all $x$, then $g=1/(M-f)$ is continuous and positive on $[a,b]$, so it is bounded by the first step, say $g\le K$. That gives $f\le M-1/K$, contradicting that $M$ is the least upper bound. The minimum follows by applying this to $-f$.

### Every hypothesis is needed
- Open interval: $f(x)=x$ on $(0,1)$ has no maximum or minimum.
- Unbounded domain: $e^x$ on $\mathbb R$ has neither.
- Discontinuity: $f(x)=x$ on $[0,1)$ with $f(1)=0$ has supremum $1$, never attained.

### Closed interval method
To find the absolute extrema of a continuous $f$ on $[a,b]$, evaluate $f$ at the critical points in $(a,b)$ (where $f'=0$ or $f'$ does not exist) and at $a,b$; the largest and smallest values are the extrema. This works because an interior extremum is a critical point (Fermat; proved in [[Rolle's Theorem]]).

### Closed bounded regions in the plane
For continuous $f$ on a closed bounded $D\subset\mathbb R^2$, compare the values at the interior critical points with the extreme values on the boundary. The boundary is usually parametrized piece by piece, or handled with [[Lagrange Multipliers]].

## Examples
$f(x,y)=x^2-2xy+2y$ on the rectangle $[0,3]\times[0,2]$.
- *Interior.* $f_x=2x-2y$ and $f_y=-2x+2$ vanish at $(1,1)$, where $f=1$.
- *Boundary.*
  - $y=0$: $f=x^2\in[0,9]$.
  - $x=3$: $f=9-4y\in[1,9]$.
  - $y=2$: $f=(x-2)^2\in[0,4]$, with minimum $0$ at $(2,2)$.
  - $x=0$: $f=2y\in[0,4]$.
- *Conclusion.* The absolute maximum is $9$ at $(3,0)$, and the absolute minimum is $0$ at $(0,0)$ and $(2,2)$.

## See also
[[Compactness]], [[Rolle's Theorem]], [[Mean Value Theorem]], [[Optimality Conditions (Unconstrained)]], [[Lagrange Multipliers]], [[Limit and Continuity (Multivariable)]]
