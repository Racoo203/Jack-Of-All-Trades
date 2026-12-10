---
title: "Fourier Transform"
domain: "Mathematical Foundations"
course: "Integral Transforms"
course_name: "Mathematical Methods for Physics"
unit: "Fourier Analysis"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Formulario 02 (transformada de Fourier); F1009 Tarea 5 §0.5"
tags: [integral-transforms, fourier-analysis]
---
## Definition
Course convention (ordinary frequency $\alpha$, the $2\pi$ in the exponent):
$$\hat f(\alpha)=\mathcal{F}\{f\}(\alpha)=\int_{-\infty}^{\infty}f(t)\,e^{-2\pi i\alpha t}\,dt,\qquad f(t)=\int_{-\infty}^{\infty}\hat f(\alpha)\,e^{2\pi i\alpha t}\,d\alpha .$$
It is defined for $f\in L^1(\mathbb{R})$ and extends to $L^2(\mathbb{R})$. With this convention no $\frac{1}{2\pi}$ factors appear anywhere.

Notation: physics and engineering often use angular frequency, $F(\omega)=\int f(t)e^{-i\omega t}dt$ with inverse $\frac{1}{2\pi}\int F(\omega)e^{i\omega t}d\omega$. The two are related by $\omega=2\pi\alpha$.

## Properties
### From Fourier series
For a function of period $a$, the [[Fourier Series]] coefficients are $c_n=\frac1a\int_{-a/2}^{a/2}f(t)e^{-2\pi i(n/a)t}dt$, sampled at frequencies $n/a$ spaced $1/a$ apart. Letting $a\to\infty$, $a\,c_n\to\hat f(n/a)$ and the sum $\sum c_ne^{2\pi int/a}=\sum\hat f(n/a)e^{2\pi i(n/a)t}\frac1a$ becomes the inversion integral, a Riemann sum.

### Operational rules
| Operation on $f(t)$ | Effect on $\hat f(\alpha)$ |
|---|---|
| linear combination | linear combination |
| shift $f(t-t_0)$ | $e^{-2\pi i\alpha t_0}\hat f(\alpha)$ |
| modulation $e^{2\pi i\alpha_0t}f(t)$ | $\hat f(\alpha-\alpha_0)$ |
| scaling $f(ct)$, $c\neq0$ | $\frac{1}{\lvert c\rvert}\hat f(\alpha/c)$ |
| derivative $f'(t)$ | $2\pi i\alpha\,\hat f(\alpha)$ |
| $-2\pi it\,f(t)$ | $\hat f'(\alpha)$ |
| convolution $(f*g)(t)=\int f(s)g(t-s)\,ds$ | $\hat f(\alpha)\,\hat g(\alpha)$ |
| real and even $f$ | $\hat f$ real and even |

*Convolution theorem proof.* $\widehat{f*g}(\alpha)=\iint f(s)g(t-s)e^{-2\pi i\alpha t}\,ds\,dt$. Substitute $t=s+u$ and use Fubini: $\int f(s)e^{-2\pi i\alpha s}ds\int g(u)e^{-2\pi i\alpha u}du$. In probability this is why the characteristic function of a sum of independent variables is a product (see [[Convolution]]). The Laplace version is in [[Convolution Theorem (Laplace)]].

### Plancherel / Parseval
$\int\lvert f\rvert^2dt=\int\lvert\hat f\rvert^2d\alpha$, and $\int f\bar g\,dt=\int\hat f\,\overline{\hat g}\,d\alpha$: the transform is unitary on $L^2$ (an [[Orthonormal Basis]]-like change of coordinates, now continuous).

### Uncertainty
A function and its transform cannot both be sharply concentrated: compressing $f$ by $c$ stretches $\hat f$ by $c$ (scaling rule). Quantitatively, $\sigma_t\sigma_\alpha\ge\frac{1}{4\pi}$, with equality for Gaussians.

### Delta and constants
$\mathcal{F}\{\delta(t-t_0)\}=e^{-2\pi i\alpha t_0}$ and $\mathcal{F}\{1\}=\delta(\alpha)$, understood as generalized functions ([[Unit Step and Dirac Delta Functions]]).

### Relation to Laplace
For $f$ vanishing for $t<0$, $\hat f(\alpha)=F(s)$ at $s=2\pi i\alpha$, where $F$ is the [[Laplace Transform]]. The Laplace transform is the Fourier transform of $e^{-\sigma t}f(t)$, which is why it handles growing signals.

## Examples
1. **Box.** $f=\frac{1}{2a}\mathbf 1_{(-a,a)}$ (unit area): $\hat f(\alpha)=\frac{1}{2a}\int_{-a}^ae^{-2\pi i\alpha t}dt=\frac{\sin(2\pi a\alpha)}{2\pi a\alpha}$. As $a\to0^+$, $f\to\delta$ and $\hat f\to1$ for every $\alpha$. With a fixed height instead of $\frac{1}{2a}$, the transform shrinks to $0$ because the area does.
2. **Two-sided exponential.** $f=e^{-\lvert t\rvert}$: $\hat f(\alpha)=\int_0^\infty e^{-(1+2\pi i\alpha)t}dt+\int_0^\infty e^{-(1-2\pi i\alpha)t}dt=\frac{2}{1+4\pi^2\alpha^2}$.
3. **Gaussian.** $e^{-\pi t^2}$ is its own transform under this convention. By scaling, $e^{-t^2}\mapsto\sqrt\pi\,e^{-\pi^2\alpha^2}$. (Proof: $\hat f$ solves the same first-order ODE $\hat f'=-2\pi\alpha\hat f$, using the derivative rules, with $\hat f(0)=\int e^{-\pi t^2}=1$.)
4. **Parabolic window.** $f=(1-t^2)\mathbf 1_{(-1,1)}$: integrating by parts twice gives $\hat f(\alpha)=\dfrac{\sin(2\pi\alpha)-2\pi\alpha\cos(2\pi\alpha)}{2\pi^3\alpha^3}$, with $\hat f(0)=\tfrac43$ (the area).

## See also
[[Fourier Series]], [[Discrete Fourier Transform]], [[Laplace Transform]], [[Convolution]], [[Unit Step and Dirac Delta Functions]], [[Residue Theorem]], [[Normal distribution]]
