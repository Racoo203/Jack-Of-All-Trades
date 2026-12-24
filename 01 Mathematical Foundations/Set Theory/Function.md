---
title: "Function"
domain: "Mathematical Foundations"
course: "Set Theory"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 2, Definicion de Funcion"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B deck Sem4_c2 (Funciones); Epp, Discrete Mathematics with Applications (4th ed.)"
tags: [computational-mathematics, set-theory, functions]
---
## Definition
A **function** $f:X\to Y$ is a relation from $X$ to $Y$ ([[Binary Relation]]) such that each $x\in X$ is related to **exactly one** $y\in Y$, written $f(x)$:
1. *existence*: $\forall x\in X\ \exists y\in Y\ (x,y)\in f$;
2. *uniqueness*: $(x,y_1)\in f\land(x,y_2)\in f\to y_1=y_2$.

$X$ is the **domain** and $Y$ the **codomain**. The **image** or range is the set of values that are reached:
$$
f(X)=\{y\in Y\mid\exists x\in X,\ f(x)=y\}\subseteq Y .
$$
The **preimage** of $B\subseteq Y$ is $f^{-1}(B)=\{x\in X\mid f(x)\in B\}$. It exists for every function, even if there is no inverse function.

> [!warning] Course deck
> One slide calls $Y$ "image or codomain" as if they were the same. The codomain is declared; the image is what is actually reached. They coincide only if $f$ is surjective ([[Injective, Surjective and Bijective Functions]]).

## Properties
### Composition
If $f:X\to Y$ and $g:Y\to Z$, then $(g\circ f)(x)=g(f(x))$. $f$ acts first.
- It is **associative**: both ways of grouping give $h(g(f(x)))$.
- It is **not commutative**. With $f(x)=x+1$ and $g(x)=\sqrt x$: $(g\circ f)(x)=\sqrt{x+1}$ and $(f\circ g)(x)=\sqrt x+1$.

### Preimages respect all the operations; images do not
<!-- ADDED: canonical, not in source notes -->
$f^{-1}(B\cap C)=f^{-1}(B)\cap f^{-1}(C)$, because both sides say $f(x)\in B$ and $f(x)\in C$. For images only $f(A\cap B)\subseteq f(A)\cap f(B)$. With $f(x)=x^2$, $A=\{1\}$, $B=\{-1\}$, the left is $\varnothing$ and the right $\{1\}$.

### Counting
From a set with $m$ elements to one with $n$ there are $n^m$ functions: $m$ choices among $n$ values. In particular there are $2^{2^n}$ Boolean functions of $n$ variables ([[Boolean Algebra]]).

### Floor, ceiling and modulus
- **Floor** $\lfloor x\rfloor$: the greatest integer $\le x$. **Ceiling** $\lceil x\rceil$: the smallest integer $\ge x$. For negatives, $\lfloor-1.5\rfloor=-2$ and $\lceil-1.5\rceil=-1$.
- **Modulus**: for $m>0$, $n\bmod m=n-m\lfloor n/m\rfloor$, which is always in $\{0,\dots,m-1\}$.

<!-- CORRECTED: the deck gives -3 mod 2 = -1; changed to 1 because the deck itself defines the modulus as the non-negative remainder, and -3 = 2(-2) + 1. The value -1 is what the % operator returns in C or Java. -->
So $-3\bmod2=1$. Programming languages differ: Python gives $1$, and C and Java give $-1$. MATLAB has both, `mod` (1) and `rem` ($-1$).

## Examples
$X=\{a,b,c\}$, $Y=\{1,2,3,4\}$, $f=\{(a,1),(b,2),(c,1)\}$. Codomain $\{1,2,3,4\}$, image $\{1,2\}$, $f^{-1}(\{1\})=\{a,c\}$, $f^{-1}(\{3\})=\varnothing$.

**It is not a function** from $\{1,2,3\}$: $\{(1,a),(2,b)\}$ (3 has no value), or $\{(1,a),(1,b),(2,a),(3,a)\}$ (1 has two).

## See also
[[Injective, Surjective and Bijective Functions]], [[Binary Relation]], [[Recursive Definition]], [[Congruence Relation]], [[Linear Transformation]]
