---
title: "Discrete Fourier Transform"
domain: "Mathematical Foundations"
course: "Integral Transforms"
course_name: "Mathematical Methods for Physics"
unit: "Fourier Analysis"
course_code: "F1009"
level: BSc
status: seeding
confidence: 0
source: mixed
source_ref: "F1009 Formulario 02 (transformada de Fourier discreta); F1009 Tarea 5 §0.3–0.4"
tags: [integral-transforms, fourier-analysis, numerical-methods]
---
## Definition
For $N$ samples $x_0,\dots,x_{N-1}$ (e.g. $x_n=f(t_n)$ at equally spaced times $t_n=t_0+nh$ over one period $Nh$), with $\omega_N=e^{2\pi i/N}$:
$$X_k=\sum_{n=0}^{N-1}x_n\,\omega_N^{-kn},\qquad x_n=\frac1N\sum_{k=0}^{N-1}X_k\,\omega_N^{kn},\qquad k,n=0,\dots,N-1 .$$
In matrix form, the **Fourier matrix** $F_N=[\omega_N^{jk}]_{j,k=0}^{N-1}$ (the matrix on the course's formula sheet) has rows $1,\omega_N^{j},\omega_N^{2j},\dots$. The inverse DFT is $x=\frac1NF_NX$, and the forward DFT is $X=\overline{F_N}x$.
<!-- UNVERIFIED: the formula sheet shows the Fourier matrix with powers of ω_N but the extracted text does not show whether ω_N = e^{2πi/N} or e^{−2πi/N}; sign conventions differ between texts. Check which one the course used for the forward transform. -->
The formula sheet's step size is $h=t_{i+1}-t_i$, and the sample period is $t_f+h-t_0=Nh$.

## Properties
### Orthogonality of the Fourier matrix
$\sum_{n=0}^{N-1}\omega_N^{(j-k)n}=N\delta_{jk}$ (a geometric series of an $N$-th root of unity $\neq1$ sums to $0$; see [[Complex Numbers]]). So $\overline{F_N}^TF_N=NI$: $\frac{1}{\sqrt N}F_N$ is unitary, its columns are an orthogonal basis of $\mathbb{C}^N$ ([[Orthonormal Basis]]), and inversion is just the conjugate transpose. Parseval: $\sum\lvert x_n\rvert^2=\frac1N\sum\lvert X_k\rvert^2$.

### Trigonometric interpolation
With $c_k=X_k/N$, the trigonometric polynomial $p(t)=\sum_kc_ke^{2\pi ik(t-t_0)/(Nh)}$ passes through all samples, with frequencies $k$ taken in $-N/2<k\le N/2$ for a real, smooth interpolant. It is the discrete version of the [[Fourier Series]], and $c_k$ approximates the series coefficient $c_k$ (by the trapezoidal rule, which is very accurate for periodic functions).

### Aliasing
Frequencies $k$ and $k+N$ are indistinguishable on the grid ($\omega_N^{(k+N)n}=\omega_N^{kn}$). A signal must be sampled at more than twice its highest frequency to be recovered (Nyquist–Shannon).

### Real data
If $x$ is real, then $X_{N-k}=\overline{X_k}$, so only half the spectrum is independent.

### Fast Fourier Transform
Direct evaluation costs $O(N^2)$. Splitting into even- and odd-indexed samples gives $X_k=E_k+\omega_N^{-k}O_k$ and $X_{k+N/2}=E_k-\omega_N^{-k}O_k$, where $E,O$ are DFTs of length $N/2$. Recursing gives $O(N\log N)$ (Cooley–Tukey). This is the algorithm behind spectral analysis, fast convolution ($x*y=\operatorname{IDFT}(X\cdot Y)$ for circular convolution) and fast polynomial multiplication.

## Examples
$N=4$, $\omega_4=i$.
- $x=(1,0,0,0)$ (impulse): $X=(1,1,1,1)$, a flat spectrum.
- $x=(1,1,1,1)$ (constant): $X=(4,0,0,0)$, all energy at frequency $0$.
- $x_n=\sin(2\pi n/4)=(0,1,0,-1)$: $X_k=\omega_4^{-k}-\omega_4^{-3k}$, so $X=(0,-2i,0,2i)$. This matches $\sin\theta=\frac{e^{i\theta}-e^{-i\theta}}{2i}$: amplitude $\mp\frac{i}{2}\cdot N$ at $k=1$ and $k=3\equiv-1$. Parseval check: $\sum x_n^2=2$ and $\frac14(4+4)=2$ ✓.

## See also
[[Fourier Series]], [[Fourier Transform]], [[Complex Numbers]], [[Orthonormal Basis]], [[Convolution]]
