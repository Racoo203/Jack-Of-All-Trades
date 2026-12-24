---
title: "Modular Exponentiation"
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
source_ref: "MA2002B Module 1-2 slides; Cormen et al., Introduction to Algorithms, 4e, ch. 31"
tags: [number-theory, modular-arithmetic, algorithm]
---
## Definition
**Modular exponentiation** computes $a^k \bmod n$. The efficient method, **binary exponentiation** or square-and-multiply, reads the exponent in binary and reduces modulo $n$ after every step.

For $k=(b_t\cdots b_1b_0)_2$:

1. Set $r=1$.
2. For each bit from $b_t$ to $b_0$: set $r\leftarrow r^2\bmod n$, and if the bit is $1$, set $r\leftarrow r\cdot a\bmod n$.
3. Return $r$.

## Properties
### Correctness
Invariant: after reading some leading bits that form the number $j$, $r\equiv a^{j}\pmod n$. Reading one more bit $b$ changes $j$ into $2j+b$, and the step computes $(a^j)^2a^b=a^{2j+b}$. At the end $j=k$.

### Cost
There are $\lfloor\log_2k\rfloor+1$ squarings and at most as many multiplications, against $k-1$ products for the naive method. For a 2048-bit exponent it is at most about 4,100 products instead of roughly $2^{2048}$. No intermediate value exceeds $n^2$ because of the reductions.

This is the easy direction of the one-way function behind [[Diffie-Hellman Key Exchange]]. The hard direction is the [[Discrete Logarithm Problem]].

### Reducing the exponent first
If $\gcd(a,n)=1$, the [[Fermat-Euler Theorem]] allows $k$ to be replaced by $k\bmod\varphi(n)$. The base is reduced modulo $n$ and the exponent modulo $\varphi(n)$, not modulo $n$.

<!-- ADDED: canonical, not in source notes -->
### Timing leaks
The extra multiplication happens only when the bit is $1$. Someone who measures time or power consumption can read the bits of a private exponent. Real libraries do the same operations for every bit.

## Examples
**The class exercise**: verify that $5^{38}\equiv4\pmod{11}$.

*With Fermat.* $5^{10}\equiv1$, so $5^{38}=(5^{10})^3\cdot5^8\equiv5^8$. Then $5^2=25\equiv3$, and $5^8=(5^2)^4\equiv3^4=81\equiv4$.

*With binary exponentiation*, $38=(100110)_2$:

| Bit | Square | Multiply by 5 | $r$ |
|---|---|---|---|
| 1 | 1 | 5 | 5 |
| 0 | 25 | | 3 |
| 0 | 9 | | 9 |
| 1 | 81, that is 4 | 20 | 9 |
| 1 | 81, that is 4 | 20 | 9 |
| 0 | 81 | | 4 |

```python
def power(a, k, n):
    r = 1
    for bit in bin(k)[2:]:
        r = r * r % n
        if bit == "1":
            r = r * a % n
    return r

power(5, 38, 11), pow(5, 38, 11)   # (4, 4)
```

## See also
[[Fermat-Euler Theorem]], [[Discrete Logarithm Problem]], [[Diffie-Hellman Key Exchange]], [[RSA Cryptosystem]], [[Primitive Root]], [[Congruence Relation]]
