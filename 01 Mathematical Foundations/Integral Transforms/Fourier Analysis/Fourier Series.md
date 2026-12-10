---
title: "Fourier Series"
domain: "Mathematical Foundations"
course: "Integral Transforms"
course_name: "Mathematical Methods for Physics"
unit: "Fourier Analysis"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Sesión 13 slides (Series de Fourier); F1009 Formulario 02"
tags: [integral-transforms, fourier-analysis]
---
## Definition
Let $f$ be periodic with period $a$ and square-integrable over one period ($f\in L^2_p(0,a)$, see [[Normed Vector Space]]). With the inner product $\langle f,g\rangle=\int_0^af\bar g\,dt$:

**Real form** (course formula sheet):
$$f(t)\sim a_0+\sum_{n=1}^\infty\left[a_n\cos\frac{2\pi nt}{a}+b_n\sin\frac{2\pi nt}{a}\right],$$
$$a_0=\frac1a\int_0^af(t)\,dt,\quad a_n=\frac2a\int_0^af(t)\cos\frac{2\pi nt}{a}\,dt,\quad b_n=\frac2a\int_0^af(t)\sin\frac{2\pi nt}{a}\,dt .$$
**Complex form:** $f\sim\sum_{n=-\infty}^\infty c_n\,e^{2\pi int/a}$ with $c_n=\frac1a\int_0^af(t)e^{-2\pi int/a}dt$.
<!-- CORRECTED: the slides print the complex coefficient with exp(+2πnit/a) inside the integral; for the expansion in ε_n(t)=exp(2πint/a) the coefficient needs exp(−2πint/a) (projection onto ε_n uses the complex conjugate). -->
The **trigonometric polynomials** of degree $\le N$ form the subspace $T_N=\operatorname{span}\{e^{2\pi int/a}:\lvert n\rvert\le N\}$.

## Properties
### Best approximation (the slides' main theorem)
For $f\in L^2_p(0,a)$ there is a unique $f_N\in T_N$ minimising $\lVert f-p\rVert_2$ over $p\in T_N$, namely the partial sum $f_N=\sum_{\lvert n\rvert\le N}c_ne^{2\pi int/a}$.
*Proof.* The functions $\varepsilon_n(t)=e^{2\pi int/a}$ are orthogonal: $\langle\varepsilon_n,\varepsilon_m\rangle=\int_0^ae^{2\pi i(n-m)t/a}dt=a\,\delta_{nm}$. So $f_N$ is the [[Orthogonal Projection]] of $f$ onto $T_N$, with coefficients $\langle f,\varepsilon_n\rangle/\langle\varepsilon_n,\varepsilon_n\rangle=c_n$. The best-approximation theorem for projections finishes it. The real coefficients follow from $\cos$ and $\sin$ being orthogonal too, with $\int_0^a\cos^2=\int_0^a\sin^2=a/2$, which is where the factor $2/a$ comes from.

### Convergence
- **In $L^2$:** $\lVert f-f_N\rVert_2\to0$ for every $f\in L^2_p$ (completeness of the trigonometric system). The formula sheet's "error" is exactly $\lVert f-p_N\rVert_2$.
- **Pointwise (Dirichlet):** if $f$ is piecewise $C^1$, the series converges at every $t$ to $\frac12[f(t^+)+f(t^-)]$: to $f(t)$ where it is continuous, and to the midpoint of the jump otherwise.
- **Gibbs phenomenon:** near a jump the partial sums overshoot by about $9\%$ of the jump, however large $N$ is.

### Parseval's identity
$\frac1a\int_0^a\lvert f\rvert^2dt=\sum_n\lvert c_n\rvert^2=a_0^2+\frac12\sum_{n\ge1}(a_n^2+b_n^2)$ (Pythagoras in the infinite [[Orthonormal Basis]]; energy is the sum of the energies of the harmonics).

### Symmetry shortcuts
Even $f$: $b_n=0$ (cosine series). Odd $f$: $a_0=a_n=0$ (sine series). Smoothness controls decay: a jump gives $c_n=O(1/n)$, a $C^1$ periodic function $o(1/n)$, and so on. Term-by-term differentiation multiplies $c_n$ by $2\pi in/a$.

### Applications
Solving the heat and wave equations by separation of variables. Spectra of periodic signals. The bridge to the [[Fourier Transform]] (period $a\to\infty$) and the [[Discrete Fourier Transform]] (sampled data).

## Examples
The lecture's square wave: $f=1$ on $[0,\pi)$, $-1$ on $[\pi,2\pi)$, period $2\pi$. It is odd about $t=0$, so $a_0=a_n=0$, and
$$b_n=\frac{1}{\pi}\left[\int_0^\pi\sin nt\,dt-\int_\pi^{2\pi}\sin nt\,dt\right]=\frac{2(1-\cos n\pi)}{n\pi}=\begin{cases}\frac{4}{n\pi}&n\text{ odd}\\0&n\text{ even}\end{cases}$$
So $f(t)\sim\frac4\pi\left(\sin t+\frac{\sin3t}{3}+\frac{\sin5t}{5}+\cdots\right)$. At $t=\pi/2$ this gives Leibniz's series $\frac\pi4=1-\frac13+\frac15-\cdots$. Parseval: $1=\frac12\sum_{n\text{ odd}}\frac{16}{n^2\pi^2}$, so $\sum_{n\text{ odd}}\frac{1}{n^2}=\frac{\pi^2}{8}$.

## See also
[[Fourier Transform]], [[Discrete Fourier Transform]], [[Orthogonal Projection]], [[Orthonormal Basis]], [[Normed Vector Space]], [[Orthogonal Polynomials]]
