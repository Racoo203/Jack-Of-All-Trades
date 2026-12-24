---
title: "Primitive Root"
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
source_ref: "MA2002B Module 1-2 slides (topic list); Hardy and Wright, An Introduction to the Theory of Numbers, ch. 6-7"
tags: [number-theory, modular-arithmetic, group-theory]
---
## Definition
A **primitive root** modulo $n$ is an integer $g$ whose powers give every residue coprime to $n$. In other words, $g$ is a generator of the [[Group of Units U(n)]], and its [[Order of an Element|order]] is $\varphi(n)$.

## Properties
<!-- ADDED: canonical, not in source notes -->
### When they exist
They exist exactly for $n=1,2,4,p^k,2p^k$ with $p$ an odd prime. In particular, every prime has one. That is, $U(n)$ is a [[Cyclic Group]] only for those $n$.

<!-- ADDED: canonical, not in source notes -->
### How to test a candidate
The order of $g$ divides $p-1$. So $g$ is a primitive root modulo $p$ if and only if
$$
g^{(p-1)/q}\not\equiv1\pmod p\quad\text{for every prime } q\mid p-1.
$$
If the order were a proper divisor of $p-1$, it would divide $(p-1)/q$ for some prime $q$, and that power would be $1$. The test needs the factorisation of $p-1$, and each power is a [[Modular Exponentiation]].

### How many there are
If $g$ is one, $g^k$ is another exactly when $\gcd(k,p-1)=1$. So a prime $p$ has $\varphi(p-1)$ primitive roots ([[Euler's Totient Function]]). They are common, and trying small numbers soon finds one.

### Role in Diffie-Hellman
In the [[Diffie-Hellman Key Exchange]] the public base should generate a large group. With a base of small order there are few possible secrets, and an attacker can try them all. In practice the prime is chosen as $p=2q+1$ with $q$ prime (a **safe prime**), so that the only possible orders are $1,2,q$ and $2q$.

## Examples
**Modulo 7** ($\varphi(7)=6$), powers $g^1,\dots,g^6$:

| $g$ | Powers | Order | Primitive root |
|---|---|---|---|
| 1 | 1, 1, 1, 1, 1, 1 | 1 | no |
| 2 | 2, 4, 1, 2, 4, 1 | 3 | no |
| 3 | 3, 2, 6, 4, 5, 1 | 6 | **yes** |
| 4 | 4, 2, 1, 4, 2, 1 | 3 | no |
| 5 | 5, 4, 6, 2, 3, 1 | 6 | **yes** |
| 6 | 6, 1, 6, 1, 6, 1 | 2 | no |

There are $\varphi(6)=2$, as expected.

**Modulo 23**: $22=2\cdot11$, so only $g^{11}$ and $g^{2}$ are checked. The primitive roots are $5,7,10,11,14,15,17,19,20,21$, which are $\varphi(22)=10$. The base $g=5$ in the worked example of [[Diffie-Hellman Key Exchange]] is one of them.

## See also
[[Cyclic Group]], [[Order of an Element]], [[Group of Units U(n)]], [[Discrete Logarithm Problem]], [[Diffie-Hellman Key Exchange]], [[Modular Exponentiation]]
