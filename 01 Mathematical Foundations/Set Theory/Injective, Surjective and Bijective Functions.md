---
title: "Injective, Surjective and Bijective Functions"
domain: "Mathematical Foundations"
course: "Set Theory"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 2, Tipos de Funciones"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B deck Sem4_c2 (Funciones)"
tags: [computational-mathematics, set-theory, functions]
---
## Definition
Let $f:X\to Y$ be a [[Function]].
- **Injective** (one to one): $f(x_1)=f(x_2)\to x_1=x_2$. No value is repeated.
- **Surjective** (onto): $\forall y\in Y\ \exists x\in X,\ f(x)=y$. All of $Y$ is reached.
- **Bijective**: both. Each $y$ comes from exactly one $x$.

If $f$ is bijective, its **inverse** $f^{-1}:Y\to X$ takes $y$ to the only $x$ with $f(x)=y$.

## Properties
### It has an inverse if and only if it is bijective
*Proof.* If $f$ is bijective, "the only $x$ with $f(x)=y$" exists (surjective) and is unique (injective), so $f^{-1}$ is a function, with $f^{-1}(f(x))=x$ and $f(f^{-1}(y))=y$. Conversely, suppose $g\circ f=\mathrm{id}_X$ and $f\circ g=\mathrm{id}_Y$. If $f(x_1)=f(x_2)$, applying $g$ gives $x_1=x_2$. And each $y=f(g(y))$ is reached. $\blacksquare$

### Composition
- The composition of injective functions is injective: $g(f(x_1))=g(f(x_2))\Rightarrow f(x_1)=f(x_2)\Rightarrow x_1=x_2$.
- The composition of surjective functions is surjective.
- $(g\circ f)^{-1}=f^{-1}\circ g^{-1}$: the last thing done is the first undone.

### Finite sets
Let $\lvert X\rvert=m$ and $\lvert Y\rvert=n$.
- If $f$ is injective, $m\le n$. This is the **pigeonhole principle**: with $m>n$, two elements share a value. That is why every hash function with more keys than places has collisions ([[Hashing Tables]]).
- If $f$ is surjective, $m\ge n$.
- If $m=n$, injective and surjective are equivalent. In infinite sets they are not: $n\mapsto2n$ on $\mathbb N$ is injective and not surjective.

**Count.** There are $n(n-1)\cdots(n-m+1)$ injective functions, and $n!$ bijective ones if $m=n$ ([[Symmetric Group]]).

### It depends on the domain and the codomain
$f(x)=x^2$ is not injective or surjective from $\mathbb R$ to $\mathbb R$. It is bijective from $[0,\infty)$ to $[0,\infty)$, with inverse $\sqrt y$.

### How to prove it
- Injective: suppose $f(x_1)=f(x_2)$ and reach $x_1=x_2$. To refute it, two values with the same result.
- Surjective: take any $y$, solve $f(x)=y$, and check that $x$ is in the domain.

## Examples
$f:\mathbb R\to\mathbb R$, $f(x)=3x-5$. Injective: $3x_1-5=3x_2-5\Rightarrow x_1=x_2$. Surjective: $x=\frac{y+5}3$ is real. Its inverse is $f^{-1}(y)=\frac{y+5}3$.

The same formula from $\mathbb Z$ to $\mathbb Z$ is injective and not surjective: $3x-5=0$ has no integer solution.

## See also
[[Function]], [[Countable and Uncountable Sets]], [[Symmetric Group]], [[Kernel and Image]], [[Hashing Tables]], [[Homeomorphism]]
