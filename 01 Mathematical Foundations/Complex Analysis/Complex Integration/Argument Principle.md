---
title: "Argument Principle"
domain: "Mathematical Foundations"
course: "Complex Analysis"
course_name: "Mathematical Methods for Physics"
unit: "Complex Integration"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [complex-analysis, contour-integration, residues]
---
## Definition
Let $f$ be meromorphic (holomorphic except for poles) on an open set containing a positively oriented simple closed curve $\gamma$ and its interior, with no zeros or poles on $\gamma$. Then
$$\frac{1}{2\pi i}\oint_\gamma\frac{f'(z)}{f(z)}\,dz=Z-P,$$
where $Z$ and $P$ are the numbers of zeros and poles of $f$ inside $\gamma$, counted with multiplicity. The left side equals the **winding number** of the image curve $f(\gamma)$ around $0$: the net number of times $\arg f$ increases by $2\pi$ along $\gamma$.

## Properties
### Proof
Near a zero of order $m$, $f=(z-a)^mg$ with $g(a)\neq0$, so $\frac{f'}{f}=\frac{m}{z-a}+\frac{g'}{g}$, which has residue $m$. Near a pole of order $m$, $f=(z-b)^{-m}g$, and the residue of $f'/f$ is $-m$. Everywhere else $f'/f$ is holomorphic. Apply the [[Residue Theorem]].
Since $\frac{f'}{f}=\frac{d}{dz}\log f$, the integral measures the total change of $\log f=\ln\lvert f\rvert+i\arg f$ around $\gamma$. The real part returns to its start, so only $i\,\Delta\arg f$ survives, which is where the name comes from.

### Rouché's theorem
If $\lvert g\rvert<\lvert f\rvert$ on $\gamma$, then $f$ and $f+g$ have the same number of zeros inside $\gamma$. (The image of $\gamma$ under $f+g$ cannot wind differently around $0$ than under $f$ when the perturbation is smaller than the distance to $0$.) Used to locate polynomial roots.

### Nyquist stability criterion
Apply the principle to $1+G(s)H(s)$ along the Nyquist contour (the right half-plane). The number of closed-loop right-half-plane poles equals the encirclements of $-1$ by the open-loop plot plus the open-loop right-half-plane poles. See [[Nyquist Stability Criterion]] (the clockwise orientation there flips the sign convention).

## Examples
$f(z)=\frac{z^3}{z-\frac12}$ on $\lvert z\rvert=1$: $Z=3$ (zero of order 3 at $0$), $P=1$ (pole at $\tfrac12$), so $\frac{1}{2\pi i}\oint f'/f\,dz=2$: the image curve winds twice around the origin.
Rouché: $z^5+3z+1$ on $\lvert z\rvert=1$. Take $f=3z$, $g=z^5+1$: $\lvert g\rvert\le2<3=\lvert f\rvert$, so there is exactly one root in the unit disc.

## See also
[[Residue Theorem]], [[Laurent Series]], [[Nyquist Stability Criterion]], [[Complex Exponential and Logarithm]]
