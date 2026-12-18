---
title: "Mean Value Theorem"
domain: "Mathematical Foundations"
course: "Real Analysis"
unit: "Differentiation"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [real-analysis, differentiation]
---
## Definition
**Mean Value Theorem (Lagrange).** If $f$ is continuous on $[a,b]$ and differentiable on $(a,b)$, there is $c\in(a,b)$ with
$$f'(c)=\frac{f(b)-f(a)}{b-a}.$$
Geometrically, some tangent line is parallel to the secant through $(a,f(a))$ and $(b,f(b))$. Physically, at some instant the instantaneous velocity equals the average velocity.

## Properties
### Proof
Subtract the secant line: $h(x)=f(x)-f(a)-\frac{f(b)-f(a)}{b-a}(x-a)$. Then $h$ is continuous on $[a,b]$, differentiable on $(a,b)$, and $h(a)=h(b)=0$. By [[Rolle's Theorem]] there is $c$ with $0=h'(c)=f'(c)-\frac{f(b)-f(a)}{b-a}$.

### Consequences
- $f'\equiv0$ on an interval ⇒ $f$ is constant there. Hence two antiderivatives differ by a constant.
- $f'>0$ ⇒ $f$ is strictly increasing; $f'\ge0$ ⇒ non-decreasing.
- $\lvert f'\rvert\le M$ ⇒ $\lvert f(x)-f(y)\rvert\le M\lvert x-y\rvert$ (Lipschitz). This is the estimate behind error bounds and [[Contraction Mapping|contraction]] arguments.

### Cauchy's Mean Value Theorem
If $f,g$ are continuous on $[a,b]$ and differentiable on $(a,b)$, there is $c$ with
$$[f(b)-f(a)]\,g'(c)=[g(b)-g(a)]\,f'(c).$$
*Proof.* Apply Rolle to $h(x)=[f(b)-f(a)]g(x)-[g(b)-g(a)]f(x)$, which has $h(a)=h(b)$. It is the step that proves L'Hôpital's rule, and the case $g(x)=x$ is the ordinary MVT.

### Several variables
If $f:\mathbb R^n\to\mathbb R$ is differentiable on an open set containing the segment from $\mathbf a$ to $\mathbf b$, there is $\mathbf c$ on the segment with $f(\mathbf b)-f(\mathbf a)=\nabla f(\mathbf c)\cdot(\mathbf b-\mathbf a)$. Apply the MVT to $g(t)=f(\mathbf a+t(\mathbf b-\mathbf a))$ and use the [[Chain Rule (Multivariable)]].

For vector-valued functions the equality fails: $\mathbf r(t)=\langle\cos t,\sin t\rangle$ on $[0,2\pi]$ has $\mathbf r(2\pi)-\mathbf r(0)=\mathbf 0$, but $\lVert\mathbf r'(t)\rVert=1$ for all $t$. Only the inequality $\lVert\mathbf f(\mathbf b)-\mathbf f(\mathbf a)\rVert\le\sup\lVert D\mathbf f\rVert\,\lVert\mathbf b-\mathbf a\rVert$ survives.

### Integral version
If $f$ is continuous on $[a,b]$, there is $c$ with $\int_a^bf=f(c)(b-a)$. Apply the MVT to $F(x)=\int_a^xf$.

## Examples
$f(x)=x^3-x$ on $[0,2]$: the secant slope is $\frac{6-0}{2}=3$, and $f'(c)=3c^2-1=3$ gives $c=2/\sqrt3\approx1.155\in(0,2)$.

$\lvert\sin x-\sin y\rvert\le\lvert x-y\rvert$ for all $x,y$, since $\lvert\cos\rvert\le1$.

## See also
[[Rolle's Theorem]], [[Taylor's Theorem]], [[Extreme Value Theorem]], [[Schwarz's Theorem]], [[Tangent Plane and Linear Approximation]], [[Contraction Mapping]]
