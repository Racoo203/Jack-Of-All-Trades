---
title: "Cryptographic Key Management"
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
source_ref: "CCNA Security v2.0, ch. 7; NIST SP 800-57 Part 1 Rev. 5"
tags: [cryptography, key-management]
---
## Definition
**Key management** covers the whole life of a key: generation, verification, exchange, storage, use, change, revocation and destruction. With good algorithms, this is where systems fail.

## Properties
### The life of a key
| Stage | What is needed |
|---|---|
| Generation | a cryptographic random generator, never a clock or a phrase |
| Verification | reject weak keys, such as the four of [[Data Encryption Standard (DES)]] |
| Exchange | [[Diffie-Hellman Key Exchange]], or encrypted with another key |
| Storage | encrypted, in a manager or a hardware module |
| Use | one key for one purpose |
| Change | before too much data accumulates or time passes |
| Revocation | a way to tell everyone that it no longer counts |
| Destruction | erase every copy. If the data was encrypted, erasing the key erases the data |

### Key space
A key of $k$ bits has $2^k$ possible values, and each additional bit doubles them. It holds only if the key is chosen uniformly. An 8-digit PIN stored in 128 bits still has $10^8\approx2^{27}$ values.

### How long
<!-- CORRECTED: original said asymmetric keys of 1024 bits or more "can be trusted"; changed because NIST has disallowed 1024-bit RSA and Diffie-Hellman for years and 2048 bits is the current minimum -->
Lengths of comparable strength, following NIST:

| Strength | Symmetric | RSA and Diffie-Hellman | Elliptic curves | Hash (collisions) |
|---|---|---|---|---|
| 80, no longer allowed | 80 | 1024 | 160 | 160 |
| 112, minimum | 112 | 2048 | 224 | 224 |
| 128 | 128 | 3072 | 256 | 256 |
| 192 | 192 | 7680 | 384 | 384 |
| 256 | 256 | 15360 | 512 | 512 |

In the hash column, a collision takes $2^{n/2}$ attempts ([[Cryptographic Hash Function]]). The RSA column grows faster than linearly because factoring is faster than brute force.

### Kinds of keys
Symmetric keys for data, asymmetric pairs for agreement and signatures, and keys for authentication codes. **Session keys** are created for one conversation and erased afterwards. **Master keys** only encrypt other keys. With this hierarchy, changing the master key does not require encrypting the data again.

<!-- ADDED: canonical, not in source notes -->
### Forward secrecy
If the session key comes from temporary Diffie-Hellman values that are erased, whoever steals the server's long-term key later cannot decrypt recorded conversations. [[Transport Layer Security (TLS)]] 1.3 demands it.

## Examples
**Encrypting a backup.** A random data key encrypts the file. The data key is encrypted with a master key kept in a manager, and stored beside the file. To give access to another person, only the data key is encrypted again, and not the terabyte of backup. It is called *envelope encryption*.

## See also
[[Secrets Management]], [[Symmetric Encryption]], [[Diffie-Hellman Key Exchange]], [[Public Key Infrastructure (PKI)]], [[Cryptanalysis]], [[Cryptographic Hash Function]]
