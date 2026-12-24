---
title: "Rolle's Theorem"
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
**Rolle's Theorem.** Let $f$ be continuous on $[a,b]$ and differentiable on $(a,b)$, with $f(a)=f(b)$. Then there is $c\in(a,b)$ with $f'(c)=0$.

## Properties
### Fermat's lemma
If $f$ has a local maximum or minimum at an interior point $c$ and $f'(c)$ exists, then $f'(c)=0$.
*Proof* (maximum case). For small $h>0$, $\frac{f(c+h)-f(c)}{h}\le0$, and for small $h<0$ the same quotient is $\ge0$. The two one-sided limits are both $f'(c)$, so $f'(c)\le0\le f'(c)$.

### Proof of Rolle
By the [[Extreme Value Theorem]], $f$ attains a maximum $M$ and a minimum $m$ on $[a,b]$. If $M=m$, $f$ is constant and every $c$ works. Otherwise one of them differs from the common endpoint value $f(a)=f(b)$, so it is attained at an interior point $c$, and Fermat's lemma gives $f'(c)=0$.

### Every hypothesis is needed
- Differentiability: $\lvert x\rvert$ on $[-1,1]$ has equal endpoint values but no horizontal tangent.
- Continuity at an endpoint: $f(x)=x$ on $[0,1)$ with $f(1)=0$.
- Equal endpoint values: $f(x)=x$ on $[0,1]$.

### Counting roots
Between two zeros of a differentiable $f$ there is a zero of $f'$. Hence if $f'$ has no zeros, $f$ has at most one; if $f'$ has $k$ zeros, $f$ has at most $k+1$.

## Examples
$f(x)=x^3+x-1$ has exactly one real root. It has at least one by the intermediate value theorem, since $f(0)=-1<0<1=f(1)$. It has at most one because $f'(x)=3x^2+1>0$, so Rolle forbids a second zero.

## See also
[[Mean Value Theorem]], [[Extreme Value Theorem]], [[Taylor's Theorem]], [[Optimality Conditions (Unconstrained)]], [[Polynomial Interpolation]]
