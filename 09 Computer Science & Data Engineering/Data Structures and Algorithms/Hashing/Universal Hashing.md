---
title: "Universal Hashing"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Hashing"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, §11.3.4"
tags: [data-structures-algorithms]
---
## Definition
Let $m>0$ and $p$ a prime number such that $p>m$ and $p \geq |U|$, where $U$ is the universe of keys. Given $a \in \{1,\dots,p-1\}$ and $b \in \{0,\dots,p-1\}$ chosen uniformly at random, define $h_{a,b}(x) = (ax+b \mod p) \mod m$. Then, if $x \neq y$, 
$$
P(h_{a,b}(x)=h_{a,b}(y)) \leq \frac{1}{m}
$$
<!-- CORRECTED: original said "= 1/m" for any integers a, b with p > m; changed because the bound is an inequality and needs a ≠ 0, a and b random, and p at least the size of the key universe (as in Hashing Tables). -->
## Properties
### Proof of the bound
<!-- ADDED: canonical, not in source notes -->
Take $x\ne y$ in $\{0,\dots,p-1\}$ and let
$$
r=(ax+b)\bmod p,\qquad s=(ay+b)\bmod p .
$$

1. **No collision before reducing mod $m$.** $r-s\equiv a(x-y)\pmod p$. Neither factor is $0$ modulo the prime $p$, so $r\ne s$.
2. **$(a,b)\mapsto(r,s)$ is a bijection** onto the pairs with $r\ne s$. Given $(r,s)$ we recover $a\equiv(r-s)(x-y)^{-1}$ and $b\equiv r-ax\pmod p$, and there are $p(p-1)$ pairs on each side. So $(r,s)$ is uniform over the pairs of different residues.
3. **Count the collisions.** $x$ and $y$ collide when $r\equiv s\pmod m$. For a fixed $r$, the residues in $\{0,\dots,p-1\}$ congruent to $r$ modulo $m$ are at most $\lceil p/m\rceil$, one of them $r$ itself. So the number of valid $s$ is at most
$$
\left\lceil\frac pm\right\rceil-1\le\frac{p+m-1}{m}-1=\frac{p-1}m .
$$
4. There are $p-1$ equally likely values of $s$, so the probability is at most $\frac{(p-1)/m}{p-1}=\frac1m$. $\blacksquare$

Each hypothesis is used: $p$ prime and $a\ne0$ in step 1, $p\ge|U|$ so that different keys are still different modulo $p$.

### The inner step can be inverted
<!-- ADDED: canonical, not in source notes -->
Before the final reduction mod $m$, $y=(ax+b)\bmod p$ loses nothing, and
$$
x\equiv a^{-1}(y-b)\pmod p,
$$
with $a^{-1}$ the [[Modular Inverse]], from the [[Extended Euclidean Algorithm]]. So all collisions come from the reduction mod $m$.

### The guarantee is over the choice of function
<!-- ADDED: canonical, not in source notes -->
The bound holds for every pair of keys, with $a,b$ random. Once $a$ and $b$ are fixed and known, someone can choose keys that all collide. That is why the choice is made at random when the program runs.

## Examples
<!-- ADDED: canonical, not in source notes -->
**Inverting.** $y=(5x+3)\bmod13$. Since $5\cdot8=40\equiv1$, $5^{-1}=8$ and $x\equiv8(y-3)\equiv8y+2\pmod{13}$. Check: $x=4$ gives $y=23\bmod13=10$, and $8\cdot10+2=82\equiv4$.

**The bound in a small case.** With $p=5$, $m=2$, $x=0$, $y=1$ there are $4\cdot5=20$ functions, and 8 of them make 0 and 1 collide: probability $0.4\le\tfrac12$.

## See also
[[Congruence Relation]], [[Hashing Tables]], [[Dictionary]], [[Modular Inverse]], [[Linear Congruence]]
