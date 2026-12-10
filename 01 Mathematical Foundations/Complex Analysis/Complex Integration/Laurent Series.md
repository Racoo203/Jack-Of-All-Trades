---
title: "Laurent Series"
domain: "Mathematical Foundations"
course: "Complex Analysis"
course_name: "Mathematical Methods for Physics"
unit: "Complex Integration"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Unit 2 contents (series, singularidades)"
tags: [complex-analysis, series, singularities]
---
## Definition
If $f$ is holomorphic on an annulus $A=\{r<\lvert z-z_0\rvert<R\}$ ($0\le r<R\le\infty$), then on $A$
$$f(z)=\sum_{n=-\infty}^{\infty}a_n(z-z_0)^n,\qquad a_n=\frac{1}{2\pi i}\oint_{\lvert z-z_0\rvert=\rho}\frac{f(z)}{(z-z_0)^{n+1}}\,dz\quad(r<\rho<R),$$
converging absolutely and uniformly on closed sub-annuli. The negative-power part is the **principal part**. The coefficient $a_{-1}$ is the **residue** $\operatorname{Res}(f,z_0)$ when $r=0$.

## Properties
### Existence (sketch)
Apply [[Cauchy's Integral Formula]] to the region between two circles of radii $r<\rho_1<\rho_2<R$: $f(z)=\frac{1}{2\pi i}\oint_{\rho_2}\frac{f(w)}{w-z}dw-\frac{1}{2\pi i}\oint_{\rho_1}\frac{f(w)}{w-z}dw$. On the outer circle expand $\frac{1}{w-z}=\sum\frac{(z-z_0)^n}{(w-z_0)^{n+1}}$ (since $\lvert z-z_0\rvert<\lvert w-z_0\rvert$), which gives the non-negative powers. On the inner circle expand $\frac{-1}{w-z}=\sum\frac{(w-z_0)^n}{(z-z_0)^{n+1}}$, which gives the negative powers. The expansion is unique, so any method of finding it (geometric series, known Taylor series) gives the right coefficients.

### Classification of isolated singularities
For $f$ holomorphic on $0<\lvert z-z_0\rvert<R$:
| Type | Principal part | Behaviour near $z_0$ |
|---|---|---|
| **Removable** | none | bounded; $f$ extends holomorphically (e.g. $\frac{\sin z}{z}$ at $0$) |
| **Pole of order $m$** | finitely many terms, $a_{-m}\neq0$ | $\lvert f\rvert\to\infty$; $(z-z_0)^mf$ is holomorphic and nonzero at $z_0$ |
| **Essential** | infinitely many terms | wild: by Casorati–Weierstrass, $f$ comes arbitrarily close to every value (e.g. $e^{1/z}$) |
If $f=g/h$ with $g(z_0)\neq0$ and $h$ having a zero of order $m$ at $z_0$, then $f$ has a pole of order $m$.

### Residue formulas
- Simple pole: $\operatorname{Res}(f,z_0)=\lim_{z\to z_0}(z-z_0)f(z)$. If $f=g/h$ with $h(z_0)=0\neq h'(z_0)$ and $g(z_0)\neq0$: $\operatorname{Res}=\dfrac{g(z_0)}{h'(z_0)}$.
- Pole of order $m$: $\operatorname{Res}(f,z_0)=\dfrac{1}{(m-1)!}\lim_{z\to z_0}\dfrac{d^{m-1}}{dz^{m-1}}\big[(z-z_0)^mf(z)\big]$.
- Essential singularity: read $a_{-1}$ from the series.

### Expansion depends on the annulus
The same function has different Laurent series in different annuli around the same point: see the example.

## Examples
$f(z)=\frac{1}{z(z-1)}$ around $z_0=0$.
- On $0<\lvert z\rvert<1$: $\frac{1}{z(z-1)}=-\frac1z\cdot\frac{1}{1-z}=-\frac1z-1-z-z^2-\cdots$. Simple pole, residue $-1$.
- On $\lvert z\rvert>1$: $\frac{1}{z(z-1)}=\frac{1}{z^2}\cdot\frac{1}{1-1/z}=\frac{1}{z^2}+\frac{1}{z^3}+\cdots$. Here the coefficient $a_{-1}=0$. That is not a residue at $0$, but it does equal $\frac{1}{2\pi i}\oint_{\lvert z\rvert=2}f\,dz$: the residues at $0$ and $1$ ($-1$ and $+1$) cancel.
$e^{1/z}=\sum_{n\ge0}\frac{1}{n!\,z^n}$: essential singularity at $0$, residue $1$.

## See also
[[Residue Theorem]], [[Cauchy's Integral Formula]], [[Holomorphic Function]], [[Argument Principle]]
