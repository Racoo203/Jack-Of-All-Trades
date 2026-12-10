---
title: "Complex Exponential and Logarithm"
domain: "Mathematical Foundations"
course: "Complex Analysis"
course_name: "Mathematical Methods for Physics"
unit: "Complex Functions"
course_code: "F1009"
level: BSc
status: seeding
confidence: 0
source: mixed
source_ref: "F1009 Formulario 02 (funciones elementales); F1009 Tarea 5 §0.1; F1009 examen integrador (rama de la raíz)"
tags: [complex-analysis, elementary-functions]
---
## Definition
**Exponential.** $e^{z}=e^{x+iy}=e^x(\cos y+i\sin y)$, equivalently $\sum_{n\ge0}z^n/n!$. Euler's formula $e^{i\theta}=\cos\theta+i\sin\theta$ is the case $x=0$.

**Trigonometric and hyperbolic functions.** $\cos z=\frac{e^{iz}+e^{-iz}}{2}$, $\sin z=\frac{e^{iz}-e^{-iz}}{2i}$, $\cosh z=\frac{e^z+e^{-z}}{2}$, $\sinh z=\frac{e^z-e^{-z}}{2}$. So $\cos(iz)=\cosh z$, $\sin(iz)=i\sinh z$, $\tan(iz)=i\tanh z$.

**Logarithm (multivalued).** For $z=re^{i\theta}\neq0$, the solutions $w$ of $e^w=z$ are
$$\log z=\ln r+i(\theta+2\pi n),\qquad n\in\mathbb{Z}.$$
The **principal branch** $\operatorname{Log}z=\ln\lvert z\rvert+i\operatorname{Arg}z$ with $\operatorname{Arg}\in(-\pi,\pi)$ is holomorphic on $\mathbb{C}\setminus(-\infty,0]$ (the branch cut).

**Complex powers.** $z^w=e^{w\log z}$: multivalued in general, single-valued when $w$ is an integer, $n$-valued when $w=1/n$. A **branch** of $z^{1/2}$ on $-\pi<\theta<\pi$ is $g(z)=\sqrt r\,e^{i\theta/2}$.

## Properties
### Exponential
$e^{z+w}=e^ze^w$; $\lvert e^z\rvert=e^{\operatorname{Re}z}>0$, so $e^z\neq0$; $e^z$ is $2\pi i$-periodic, hence not injective on $\mathbb{C}$ (this is why the log is multivalued). $(e^z)'=e^z$. It maps horizontal lines to rays and vertical segments of length $2\pi$ to circles.

### Logarithm and branches
$e^{\log z}=z$ for every value, but $\log(e^z)=z+2\pi in$. Identities like $\operatorname{Log}(zw)=\operatorname{Log}z+\operatorname{Log}w$ hold only modulo $2\pi i$. On its domain, $(\operatorname{Log}z)'=1/z$. Proof: inverse function rule, since $(e^w)'=e^w=z\neq0$.

### Branch derivatives
For the branch $g(z)=\sqrt r\,e^{i\theta/2}$ ($r>0$, $-\pi<\theta<\pi$): $g(z)^2=z$, so differentiating gives $2g(z)g'(z)=1$, i.e. $g'(z)=\frac{1}{2g(z)}$. A composite $G(z)=g(\varphi(z))$ is holomorphic wherever $\varphi$ is holomorphic and $\varphi(z)$ avoids the branch cut $(-\infty,0]$; then $G'=g'(\varphi)\varphi'$ by the chain rule. (The course's integrating exam applies this to $\varphi(z)=2z-2+i$: its imaginary part is $2\operatorname{Im}z+1$, which is never $0$ when $\operatorname{Im}z>-\tfrac12$, so the image never lands on the cut.)
<!-- UNVERIFIED: the exam asks for the half-plane Re(z) > 0; with φ(z)=2z−2+i, φ(z) lands on the negative real axis when Im z = −1/2 and Re z < 1, which includes points with Re z > 0. Check the exam's intended domain (perhaps Im z > 0, or a different branch). -->

### Trig functions are unbounded
$\sin(iy)=i\sinh y$ is unbounded. This is consistent with Liouville's theorem: a bounded entire function is constant.

## Examples
- $\exp(-i\pi/2)=-i$.
- $e^z=-1-i$: $\lvert-1-i\rvert=\sqrt2$, $\arg=-3\pi/4$, so $z=\tfrac12\ln2+i\left(-\tfrac{3\pi}{4}+2\pi n\right)$.
- $(-1)^{2i}=e^{2i\log(-1)}=e^{2i\cdot i(\pi+2\pi n)}=e^{-2\pi(2n+1)}$: infinitely many real values. The principal value is $e^{-2\pi}$.
- $\sin i=i\sinh1\approx1.1752\,i$ and $\cos i=\cosh1\approx1.5431$.

## See also
[[Complex Numbers]], [[Holomorphic Function]], [[Laurent Series]], [[Conformal Mapping]]
