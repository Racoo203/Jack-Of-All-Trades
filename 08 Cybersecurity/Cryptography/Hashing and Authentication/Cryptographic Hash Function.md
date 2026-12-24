---
title: "Cryptographic Hash Function"
domain: "Cybersecurity"
course: "Cryptography"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 2, Cryptography Foundations"
unit: "Hashing and Authentication"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "CCNA Security v2.0, ch. 7; MA2002B Module 1 slides; FIPS 180-4; Katz and Lindell, ch. 6"
tags: [cryptography, hash-functions, integrity]
---
## Definition
A **cryptographic hash function** $H:\{0,1\}^*\to\{0,1\}^n$ takes an input of any length and returns a **digest** of fixed length $n$. It has no key. It must be easy to compute and satisfy:

1. **Preimage resistance** (one way): given $h$, it is infeasible to find $x$ with $H(x)=h$.
2. **Second preimage resistance**: given $x$, it is infeasible to find $x'\ne x$ with $H(x')=H(x)$.
3. **Collision resistance**: it is infeasible to find any pair $x\ne x'$ with $H(x)=H(x')$.

## Properties
### Collisions exist, and must be hard to find
<!-- CORRECTED: original said a hash function is "collision free", with no two messages sharing a value; changed because there are infinitely many inputs and only 2^n outputs, so collisions always exist -->
There are infinitely many inputs and $2^n$ outputs, so there are collisions. "Collision free" means that nobody can find one.

### Collisions cost only $2^{n/2}$
By the birthday problem, after $q$ random digests
$$
P(\text{collision})\approx1-e^{-q^2/2^{n+1}},
$$
and the first one is expected after about $1.25\cdot2^{n/2}$ attempts, since there are $q(q-1)/2$ pairs. A preimage costs $2^n$. So a digest of $n$ bits offers $n/2$ bits of security against collisions, and 256 bits is the usual minimum.

### Known functions
| Function | Digest (bits) | State |
|---|---|---|
| MD5 | 128 | broken: collisions in seconds |
| SHA-1 | 160 | broken: first collision published in 2017 |
| SHA-2 (SHA-224, 256, 384, 512) | the number in the name | recommended |
| SHA-3 | 224 to 512 | recommended, different design |

### What it gives and what it does not
The digest detects *accidental* changes. Alone it does not detect an attacker, who changes the message and computes the digest again. For that, a key is needed ([[Message Authentication Code (HMAC)]]), a [[Digital Signature Scheme]], or a digest received by another route.

### Not the same as the hash of a table
The function of [[Hashing Tables]] only has to distribute the keys well and quickly. Collisions there are normal. A cryptographic one is slower and resists someone looking for them on purpose.

### Not for passwords
SHA-256 is too *fast*. For passwords, a slow function with salt is used ([[Secrets Management]]).

### Uses
Integrity of files, signatures (the digest is signed, and not the message), blocks chained in a [[Blockchain]], [[Proof of Work]], and names for content, as in Git.

## Examples
**A minimal change.** SHA-256 of `abc` begins `ba7816bf8f01cfea`, and that of `abd` begins `a52d159f262b2c6d`. They differ in 122 of the 256 bits, about half.

**A real collision in a short hash.** Keeping only the first 32 bits of SHA-256 and hashing the numbers 0, 1, 2… as text, `69235` and `95303` give the same value `c11eb5e6`. It appeared after about 95,000 attempts. The theory expects $1.25\cdot2^{16}\approx82{,}000$, and a preimage would need 4 thousand million.

## See also
[[Message Authentication Code (HMAC)]], [[Digital Signature Scheme]], [[Hashing Tables]], [[Universal Hashing]], [[Secrets Management]], [[Blockchain]], [[Proof of Work]], [[Merkle Tree]], [[Digital Forensics]]
