---
title: "Double Integral"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
unit: "Multiple Integrals"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [multivariable-calculus, multiple-integrals]
---
## Definition
Let $f$ be bounded on a rectangle $R=[a,b]\times[c,d]$. Partition $R$ into subrectangles $R_{ij}$ of area $\Delta A_{ij}$ and pick sample points $(x_{ij}^*,y_{ij}^*)\in R_{ij}$. The **double integral** is
$$\iint_R f(x,y)\,dA=\lim_{\lVert P\rVert\to0}\sum_{i,j}f(x_{ij}^*,y_{ij}^*)\,\Delta A_{ij},$$
when the limit exists and is the same for every choice of sample points. In that case $f$ is **integrable**.

For a bounded region $D$, enclose it in a rectangle $R$ and integrate the extension $F$ of $f$ by zero: $\iint_D f\,dA=\iint_R F\,dA$.

## Properties
### Which functions are integrable
A function that is continuous on $R$ is integrable. More generally, a bounded function is integrable if it is discontinuous only on a set of zero area (for example finitely many smooth curves). This is why the zero extension works for regions bounded by smooth curves.

### Linearity, order and additivity
- $\iint(af+bg)=a\iint f+b\iint g$.
- $f\le g$ on $D$ ⇒ $\iint_Df\le\iint_Dg$.
- If $D=D_1\cup D_2$ with overlap of zero area, then $\iint_D=\iint_{D_1}+\iint_{D_2}$.
- $\iint_D1\,dA=\operatorname{Area}(D)$, and $m\cdot\operatorname{Area}(D)\le\iint_Df\le M\cdot\operatorname{Area}(D)$ when $m\le f\le M$.

### Interpretations
- If $f\ge0$, the integral is the volume of the solid under the graph and above $D$.
- $\bar f=\frac1{\operatorname{Area}(D)}\iint_Df\,dA$ is the average value of $f$.
- With a density, it gives mass, charge or probability (see [[Center of Mass and Moments]], [[Joint distribution]]).

### Computing: iterated integrals
By [[Fubini's Theorem]], an integral over a rectangle is an iterated integral in either order. For general regions:
- **Type I**, $D=\{a\le x\le b,\ g_1(x)\le y\le g_2(x)\}$: $\displaystyle\iint_Df\,dA=\int_a^b\!\!\int_{g_1(x)}^{g_2(x)}f(x,y)\,dy\,dx$.
- **Type II**, $D=\{c\le y\le d,\ h_1(y)\le x\le h_2(y)\}$: $\displaystyle\iint_Df\,dA=\int_c^d\!\!\int_{h_1(y)}^{h_2(y)}f(x,y)\,dx\,dy$.

Reversing the order means describing the same region the other way; sketch it first. For round regions, [[Double Integrals in Polar Coordinates]] is often easier.

## Examples
**Type I region.** $D$ between $y=2x^2$ and $y=1+x^2$, which meet at $x=\pm1$:
$$\iint_D(x+2y)\,dA=\int_{-1}^{1}\Big[xy+y^2\Big]_{2x^2}^{1+x^2}dx=\int_{-1}^{1}(-3x^4-x^3+2x^2+x+1)\,dx=\frac{32}{15}.$$

**Reversing the order.** $\displaystyle\int_0^1\!\!\int_x^1\sin(y^2)\,dy\,dx$ has no elementary inner antiderivative. The region is $0\le x\le y\le1$, so
$$\int_0^1\!\!\int_0^y\sin(y^2)\,dx\,dy=\int_0^1y\sin(y^2)\,dy=\frac{1-\cos1}{2}\approx0.2298 .$$

## See also
[[Fubini's Theorem]], [[Double Integrals in Polar Coordinates]], [[Triple Integral]], [[Center of Mass and Moments]], [[Improper Integral]], [[Line Integral]], [[Green's Theorem]], [[Solid of Revolution]]
