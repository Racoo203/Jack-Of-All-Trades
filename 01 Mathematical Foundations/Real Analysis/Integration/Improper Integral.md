---
title: "Improper Integral"
domain: "Mathematical Foundations"
course: "Real Analysis"
unit: "Integration"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [real-analysis, integration]
---
## Definition
An integral is **improper** when its interval is unbounded or its integrand is unbounded. It is defined as a limit of proper integrals:
- **Type 1 (infinite interval).** $\displaystyle\int_a^\infty f\,dx=\lim_{t\to\infty}\int_a^tf\,dx$, and similarly for $\int_{-\infty}^b$.
- **Type 2 (unbounded integrand).** If $f$ is continuous on $(a,b]$ and unbounded near $a$: $\displaystyle\int_a^bf\,dx=\lim_{t\to a^+}\int_t^bf\,dx$, and similarly at $b$ or at an interior point.

The integral **converges** if the limit exists and is finite, and **diverges** otherwise. An integral with several problem points is split so each piece has only one, and it converges only if **every** piece does. In particular $\int_{-\infty}^\infty f=\int_{-\infty}^cf+\int_c^\infty f$ with both halves convergent independently.

## Properties
### $p$-integrals
$$\int_1^\infty\frac{dx}{x^p}\ \text{converges iff}\ p>1\ \Big(\text{value }\tfrac1{p-1}\Big),\qquad\int_0^1\frac{dx}{x^p}\ \text{converges iff}\ p<1\ \Big(\text{value }\tfrac1{1-p}\Big).$$
*Proof.* For $p\neq1$, $\int_1^tx^{-p}dx=\frac{t^{1-p}-1}{1-p}$, which has a finite limit as $t\to\infty$ iff $1-p<0$. For $p=1$ the antiderivative is $\ln t\to\infty$. The second statement is the same computation as $t\to0^+$.

### Comparison test
If $0\le f\le g$ on $[a,\infty)$ (both integrable on bounded subintervals), then $\int_a^\infty g<\infty$ implies $\int_a^\infty f<\infty$, and divergence of $\int f$ implies divergence of $\int g$. *Reason:* $t\mapsto\int_a^tf$ is non-decreasing and bounded by $\int_a^\infty g$, so it converges. The **limit comparison** form: if $f/g\to L\in(0,\infty)$, the two integrals converge or diverge together.

### Absolute convergence
If $\int\lvert f\rvert$ converges, so does $\int f$. *Proof.* $0\le f+\lvert f\rvert\le2\lvert f\rvert$, so $\int(f+\lvert f\rvert)$ converges by comparison, and $f=(f+\lvert f\rvert)-\lvert f\rvert$. The converse fails: $\int_1^\infty\frac{\sin x}{x}\,dx$ converges but $\int_1^\infty\frac{\lvert\sin x\rvert}{x}\,dx$ diverges.

### Principal value is weaker
$\int_{-\infty}^\infty x\,dx$ diverges, although $\lim_{t\to\infty}\int_{-t}^tx\,dx=0$. That symmetric limit is the Cauchy principal value, a different and weaker notion. Residue computations of real integrals in [[Residue Theorem]] often produce principal values.

## Examples
- $\displaystyle\int_0^\infty e^{-st}\,dt=\lim_{T\to\infty}\frac{1-e^{-sT}}{s}=\frac1s$ for $s>0$; it diverges for $s\le0$. This is $\mathcal L\{1\}$ in the [[Laplace Transform]], whose existence theorems are comparison tests.
- $\int_{-\infty}^\infty e^{-x^2}dx=\sqrt\pi$. It converges by comparison with $e^{1-\lvert x\rvert}$, and the value comes from [[Double Integrals in Polar Coordinates]].
- $\Gamma(s)=\int_0^\infty t^{s-1}e^{-t}\,dt$ is of type 1 at $\infty$ and of type 2 at $0$ when $s<1$. It converges iff $s>0$, by the $p$-test near $0$ ([[Gamma Function]]).
- $\int_0^1\ln x\,dx=\lim_{t\to0^+}[x\ln x-x]_t^1=-1$.

## See also
[[Laplace Transform]], [[Gamma Function]], [[Double Integrals in Polar Coordinates]], [[Fubini's Theorem]], [[Probability Density Function (PDF)]], [[Numerical Integration]]
