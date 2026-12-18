---
title: "Limit and Continuity (Multivariable)"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
course_unit: "Semana 2 - Funciones de varias variables"
unit: "Functions of Several Variables"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "MA1029 Semana 2, Actividad 3 (Límites y continuidad)"
tags: [multivariable-calculus, limits, continuity]
---
## Definition
Let $f:D\subseteq\mathbb R^2\to\mathbb R$ and let $(a,b)$ be a limit point of $D$. Then
$$\lim_{(x,y)\to(a,b)}f(x,y)=L$$
means: for every $\varepsilon>0$ there is $\delta>0$ such that $\lvert f(x,y)-L\rvert<\varepsilon$ whenever $(x,y)\in D$ and $0<\sqrt{(x-a)^2+(y-b)^2}<\delta$. The definition is the same in $\mathbb R^n$ with the Euclidean norm; it is the [[Metric Space]] definition for the Euclidean metric.

$f$ is **continuous at** $(a,b)\in D$ if $\lim_{(x,y)\to(a,b)}f(x,y)=f(a,b)$, and continuous on $D$ if it is continuous at every point of $D$ (equivalently, preimages of open sets are relatively open; see [[Continuous Function (Topology)]]).

## Properties
### Limit laws and continuous building blocks
Limits of sums, products and quotients (with non-zero denominator limit) behave as in one variable. Hence polynomials are continuous on $\mathbb R^2$, rational functions are continuous on their domain, and a composition $g\circ f$ is continuous where $f$ is continuous and $g$ is continuous at $f$'s value.

### Two-path test (non-existence)
If $f\to L_1$ along one path to $(a,b)$ and $f\to L_2\neq L_1$ along another, the limit does not exist.
*Proof.* If the limit $L$ existed, then for any path $\mathbf r(t)\to(a,b)$ staying in $D\setminus\{(a,b)\}$, the $\varepsilon$–$\delta$ condition gives $f(\mathbf r(t))\to L$; uniqueness of one-variable limits forces $L_1=L=L_2$.

Agreement along every line does **not** prove that the limit exists (second example below). To prove existence, use the definition or the squeeze test.

### Squeeze test
If $\lvert f(x,y)-L\rvert\le g(x,y)$ near $(a,b)$ and $g\to0$, then $f\to L$. Typical bounds are $\lvert x\rvert,\lvert y\rvert\le\sqrt{x^2+y^2}$ and $\frac{x^2}{x^2+y^2}\le1$.

### Polar substitution, and its trap
At the origin, write $x=r\cos\theta$, $y=r\sin\theta$. If $\lvert f-L\rvert\le G(r)$ with $G(r)\to0$ **independently of $\theta$**, the limit is $L$. A bound that depends on $\theta$ is not enough: for each fixed $\theta$, $r\to0$ is just approaching along a line.

## Examples
**Fails along lines.** $f(x,y)=\dfrac{xy}{x^2+y^2}$. Along $y=mx$, $f=\dfrac{m}{1+m^2}$, which depends on $m$ ($0$ on the axes, $\tfrac12$ on $y=x$). No limit at the origin.

**Agrees on all lines, still fails.** $f(x,y)=\dfrac{x^2y}{x^4+y^2}$. Along $y=mx$, $f=\dfrac{mx}{x^2+m^2}\to0$, and along $x=0$ it is $0$. Along the parabola $y=x^2$, $f=\tfrac12$. No limit. In polar form, $f=\dfrac{r\cos^2\theta\sin\theta}{r^2\cos^4\theta+\sin^2\theta}$ tends to $0$ for each fixed $\theta$ but not uniformly in $\theta$, which is exactly the trap above.

**Exists.** $f(x,y)=\dfrac{3x^2y}{x^2+y^2}$. Then $\lvert f\rvert\le3\lvert y\rvert\to0$, so the limit is $0$, and defining $f(0,0)=0$ makes $f$ continuous on $\mathbb R^2$.

## See also
[[Function of Several Variables]], [[Partial Derivative]], [[Tangent Plane and Linear Approximation]], [[Continuous Function (Topology)]], [[Metric Space]], [[Extreme Value Theorem]]
