---
title: "Symmetric Encryption"
domain: "Cybersecurity"
course: "Cryptography"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 2, Cryptography Foundations"
unit: "Symmetric Cryptography"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "CCNA Security v2.0, ch. 7; Katz and Lindell, ch. 3"
tags: [cryptography, symmetric-encryption]
---
## Definition
In **symmetric encryption** the same secret key encrypts and decrypts: $c=E_k(m)$, $m=D_k(c)$. Both parties must share $k$ beforehand. It provides **confidentiality**.

## Properties
### Block and stream ciphers
| | Block cipher | Stream cipher |
|---|---|---|
| Unit | fixed block, 64 or 128 bits | bit or byte |
| How | a keyed permutation of the block | XOR with a generated sequence |
| Examples | DES, 3DES, AES | RC4, A5, ChaCha20 |

A block cipher alone only encrypts one block. For a message it needs a mode ([[Block Cipher Modes of Operation]]), and some modes turn it into a [[Stream Cipher]].

### Symmetric against asymmetric
| | Symmetric | Asymmetric |
|---|---|---|
| Keys | one, shared and secret | a pair, public and private |
| Typical length | 128 to 256 bits | 2048 to 4096 (RSA), 256 (elliptic curves) |
| Speed | very fast, often in hardware | hundreds to thousands of times slower |
| Used for | the data | agreeing on keys, signatures |
| Main problem | delivering the key | knowing whose public key it is |

The lengths are not comparable. A symmetric key falls only by brute force, while RSA is attacked by factoring, which is much faster than trying keys. A 128-bit symmetric key is comparable to about 3072 bits of RSA.

### The key distribution problem
With $n$ people who want to talk in pairs, $\binom n2=n(n-1)/2$ keys are needed. For 500 people it is 124,750, each delivered through a safe channel. With key pairs it is 500 public keys. This is the reason for [[Public-Key Cryptography]].

### Both together
Real protocols are **hybrid**: public-key methods agree on a short random key, and a symmetric cipher encrypts the data with it. That is how [[Transport Layer Security (TLS)]], [[IPsec]] and SSH work.

### Choosing an algorithm
It should be public and studied for years, have keys of at least 128 bits, be fast on the hardware at hand, and have no usage restrictions. Today that means AES or ChaCha20, always in a mode that also protects integrity.

## Examples
```python
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

key = AESGCM.generate_key(bit_length=256)
nonce = os.urandom(12)                     # new for every message
c = AESGCM(key).encrypt(nonce, b"transfer 100", b"header")
AESGCM(key).decrypt(nonce, c, b"header")   # b'transfer 100'
```
If one bit of `c` or of the header changes, `decrypt` raises an error instead of returning a false text.

## See also
[[Advanced Encryption Standard (AES)]], [[Data Encryption Standard (DES)]], [[Block Cipher Modes of Operation]], [[Stream Cipher]], [[Cryptographic Key Management]], [[Public-Key Cryptography]], [[Diffie-Hellman Key Exchange]]
