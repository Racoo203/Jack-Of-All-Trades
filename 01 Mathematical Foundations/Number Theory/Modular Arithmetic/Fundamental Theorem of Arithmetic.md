---
title: "Fundamental Theorem of Arithmetic"
domain: "Mathematical Foundations"
course: "Number Theory"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 2, Cryptography Foundations"
unit: "Modular Arithmetic"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B Module 1-2 slides; Hardy and Wright, An Introduction to the Theory of Numbers, ch. 1-2"
tags: [number-theory, primes, proof]
---
## Definition
An integer $p>1$ is **prime** if its only positive divisors are $1$ and $p$. An integer $n>1$ that is not prime is **composite**.

**Fundamental theorem of arithmetic.** Every integer $n>1$ can be written as a product of primes, and the product is unique up to the order of the factors:
$$
n=p_1^{e_1}p_2^{e_2}\cdots p_r^{e_r},\qquad p_1<p_2<\dots<p_r,\ e_i\ge1.
$$

## Properties
<!-- ADDED: canonical, not in source notes -->
### Existence
By strong induction. $2$ is prime. Let $n>2$ and assume the claim for all smaller integers. If $n$ is prime there is nothing to do. Otherwise $n=ab$ with $1<a,b<n$, and both $a$ and $b$ are products of primes, so $n$ is too. $\blacksquare$

<!-- ADDED: canonical, not in source notes -->
### Euclid's lemma
If $p$ is prime and $p\mid ab$, then $p\mid a$ or $p\mid b$.

**Proof.** Suppose $p\nmid a$. Then $\gcd(a,p)=1$, and Bézout's identity ([[Extended Euclidean Algorithm]]) gives $ax+py=1$. Multiplying by $b$: $abx+pby=b$. Both terms on the left are divisible by $p$, so $p\mid b$. $\blacksquare$

### Uniqueness
Suppose $n=p_1\cdots p_r=q_1\cdots q_s$. Since $p_1$ divides the right side, Euclid's lemma says it divides some $q_j$, and as $q_j$ is prime, $p_1=q_j$. Cancel it and repeat. The process ends with no factor left on either side, so both lists are the same. $\blacksquare$

This is why $1$ is not called a prime: otherwise $6=2\cdot3=1\cdot2\cdot3$ would have several factorisations.

### Greatest common divisor and least common multiple
With $a=\prod p_i^{\alpha_i}$ and $b=\prod p_i^{\beta_i}$ (exponents may be zero),
$$
\gcd(a,b)=\prod p_i^{\min(\alpha_i,\beta_i)},\qquad \mathrm{lcm}(a,b)=\prod p_i^{\max(\alpha_i,\beta_i)},
$$
and since $\min+\max=\alpha_i+\beta_i$, we get $\gcd(a,b)\cdot\mathrm{lcm}(a,b)=ab$.

To *compute* a gcd, Euclid's algorithm is far better: it needs no factorisation.

<!-- ADDED: canonical, not in source notes -->
### There are infinitely many primes
Given any finite list $p_1,\dots,p_k$, the number $N=p_1\cdots p_k+1$ leaves remainder $1$ when divided by each of them. Its prime factors are therefore not in the list.

### Why it matters in cryptography
Multiplying two primes of 1024 bits takes microseconds. No efficient classical method is known to go back from the product to the factors. The theorem guarantees that the answer is unique. The [[RSA Cryptosystem]] rests on the difficulty of finding it.

## Examples
- $30=2\cdot3\cdot5$ and $12=2^2\cdot3$.
- $\gcd(105,24)$ by factoring: $105=3\cdot5\cdot7$ and $24=2^3\cdot3$ share only $3$, so $\gcd=3$. By Euclid: $105=4\cdot24+9$, $24=2\cdot9+6$, $9=1\cdot6+3$, $6=2\cdot3+0$. Same answer.
- $\mathrm{lcm}(105,24)=105\cdot24/3=840$.

## See also
[[Extended Euclidean Algorithm]], [[Euler's Totient Function]], [[Congruence Relation]], [[RSA Cryptosystem]], [[Modular Exponentiation]]
