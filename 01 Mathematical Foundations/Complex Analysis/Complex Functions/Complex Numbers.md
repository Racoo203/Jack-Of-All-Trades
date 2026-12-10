---
title: "Complex Numbers"
domain: "Mathematical Foundations"
course: "Complex Analysis"
course_name: "Mathematical Methods for Physics"
unit: "Complex Functions"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Formulario 02 (aritmética de complejos); F1009 Tarea 5 §0.1"
tags: [complex-analysis, complex-numbers]
---
## Definition
$\mathbb{C}=\{x+iy: x,y\in\mathbb{R}\}$ with $i^2=-1$, added componentwise and multiplied by $(a+ib)(c+id)=(ac-bd)+i(ad+bc)$. For $z=x+iy$: real part $\operatorname{Re}z=x$, imaginary part $\operatorname{Im}z=y$, **conjugate** $\bar z=x-iy$, **modulus** $\lvert z\rvert=\sqrt{x^2+y^2}$.

**Polar form.** $z=r(\cos\theta+i\sin\theta)=re^{i\theta}$ with $r=\lvert z\rvert$ and $\theta=\arg z$, an argument defined up to multiples of $2\pi$. The **principal argument** $\operatorname{Arg}z\in(-\pi,\pi]$.

## Properties
### Field structure and modulus
$\mathbb{C}$ is a field: $z^{-1}=\bar z/\lvert z\rvert^2$ for $z\neq0$. $\lvert z\rvert^2=z\bar z$; $\lvert zw\rvert=\lvert z\rvert\lvert w\rvert$; $\overline{zw}=\bar z\bar w$; triangle inequality $\lvert z+w\rvert\le\lvert z\rvert+\lvert w\rvert$. $\lvert z-w\rvert$ is the Euclidean distance in the plane.

### Multiplication in polar form
$r_1e^{i\theta_1}\cdot r_2e^{i\theta_2}=r_1r_2e^{i(\theta_1+\theta_2)}$: moduli multiply, arguments add. (Proof: the angle-addition formulas for $\cos$ and $\sin$.) So multiplying by $e^{i\alpha}$ rotates by $\alpha$, and multiplying by $i$ rotates by $90°$.

### De Moivre and $n$-th roots
$z^n=r^ne^{in\theta}$, i.e. $(\cos\theta+i\sin\theta)^n=\cos n\theta+i\sin n\theta$. The equation $w^n=z$ ($z\neq0$) has exactly $n$ solutions,
$$w_k=r^{1/n}\exp\!\left(i\,\frac{\theta+2\pi k}{n}\right),\qquad k=0,1,\dots,n-1,$$
the vertices of a regular $n$-gon on the circle of radius $r^{1/n}$. (Distinct $k$ mod $n$ give distinct angles mod $2\pi$; any root has this form, by comparing moduli and arguments.) The $n$-th roots of unity $\omega_n^k=e^{2\pi ik/n}$ sum to $0$ for $n\ge2$; they are the building blocks of the [[Discrete Fourier Transform]].

### Powers of $i$
$i^n$ cycles with period 4: $i,-1,-i,1$. So $i+i^2+i^3+i^4=0$.

### Fundamental theorem of algebra
Every non-constant complex polynomial has a root in $\mathbb{C}$, hence factors into linear factors. (Proof via Liouville's theorem, a consequence of [[Cauchy's Integral Formula]].) This is why every real matrix has complex [[Eigenvalues and Eigenvectors|eigenvalues]].

## Examples
$(-1+i\sqrt3)^{10}$: $r=2$, $\theta=2\pi/3$, so $2^{10}e^{i20\pi/3}=1024e^{i2\pi/3}=1024\left(-\tfrac12+i\tfrac{\sqrt3}{2}\right)=-512+512\sqrt3\,i$.
Cube roots of $-1+i$: $r=\sqrt2$, $\theta=3\pi/4$, so $w_k=2^{1/6}e^{i(\pi/4+2\pi k/3)}$, $k=0,1,2$, i.e. arguments $\pi/4$, $11\pi/12$, $19\pi/12$.
$\lvert3-4i\rvert\cdot\lvert4+3i\rvert=5\cdot5=25$.

## See also
[[Complex Exponential and Logarithm]], [[Holomorphic Function]], [[Eigenvalues and Eigenvectors]], [[Discrete Fourier Transform]]
