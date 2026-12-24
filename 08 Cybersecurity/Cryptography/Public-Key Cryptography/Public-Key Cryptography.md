---
title: "Public-Key Cryptography"
domain: "Cybersecurity"
course: "Cryptography"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 2, Cryptography Foundations"
unit: "Public-Key Cryptography"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "CCNA Security v2.0, ch. 7; MA2002B Module 1 slides; Diffie and Hellman (1976); NIST FIPS 203-205 (2024)"
tags: [cryptography, asymmetric-encryption]
---
## Definition
In **public-key** or **asymmetric** cryptography each person has a pair of keys that are mathematically linked: a **public** one that is published and a **private** one that is never shared. What one does, only the other undoes, and the private one cannot be computed from the public one in practice.

## Properties
### Which key for which purpose
| Goal | The sender uses | The receiver uses |
|---|---|---|
| Confidentiality | the receiver's **public** key | their own **private** key |
| Authentication and integrity (signature) | their own **private** key | the sender's **public** key |

The rule: whoever must be the *only one* able to do something uses their private key. Only Bob should read, so Bob's private key decrypts. Only Alice should be able to sign, so Alice's private key signs.

### Both at once
<!-- CORRECTED: original said Alice encrypts the hash with Bob's public key; changed because anyone can use Bob's public key, so it would not authenticate her. The next slide has Bob verify it with Alice's public key, which requires that Alice signed with her private key -->
1. Alice computes the hash of the message and signs it with *her private* key.
2. She encrypts the message with *Bob's public* key.
3. Bob decrypts with his private key, computes the hash, and compares it with the one recovered from the signature with Alice's public key.

In practice step 2 encrypts a symmetric key, and that key encrypts the message ([[Symmetric Encryption]]), because public-key operations are slow and only accept short messages.

### The hard problems
| System | Based on | Used for |
|---|---|---|
| [[RSA Cryptosystem]] | factoring | encryption and signatures |
| [[Diffie-Hellman Key Exchange]] | discrete logarithm | key agreement |
| [[ElGamal Encryption]] | discrete logarithm | encryption |
| DSA | discrete logarithm | signatures |
| [[ECDH]] and [[ECDSA]] | discrete logarithm on elliptic curves | the same with short keys |

RSA signatures are verified quickly and created slowly, because the public exponent is small. In DSA the opposite happens. The usual lengths are 2048 bits or more for RSA, and 256 for elliptic curves ([[Cryptographic Key Management]]).

### Protocols that use it
IKE for the keys of [[IPsec]], [[Transport Layer Security (TLS)]] for the web, SSH for remote sessions, and PGP for mail.

<!-- ADDED: canonical, not in source notes -->
### Textbook RSA is not enough
$c=m^e\bmod n$ is deterministic: encrypting "yes" and "no" with the public key and comparing is enough to know which was sent. Also, if $m^3<n$ with $e=3$, the message is the ordinary cube root of $c$. Real systems add randomness before encrypting (OAEP padding), and a different one for signatures (PSS).

### The remaining problem: whose key is it
Someone in the middle can hand over their own key and say that it is Bob's. The mathematics cannot tell. For that there are certificates: [[Public Key Infrastructure (PKI)]].

<!-- ADDED: canonical, not in source notes -->
### Quantum computers
Shor's algorithm would solve factoring and the discrete logarithm, on elliptic curves too. A machine large enough does not exist yet, but traffic recorded today could be decrypted later. In August 2024 NIST published the first replacements, based mainly on lattices: ML-KEM for keys, and ML-DSA and SLH-DSA for signatures. Its transition plan (IR 8547) deprecates the classical methods with 112 bits of strength after 2030 and disallows RSA and elliptic curves after 2035.

## Examples
Alice wants to send Bob a signed contract that only he can read. She signs with $d_A$ (hers, private) and encrypts with $e_B$ (Bob's, public). Eve has $e_A$ and $e_B$, because they are public. With them she can write to Bob, but she cannot read what he receives, and she cannot sign as Alice.

## See also
[[RSA Cryptosystem]], [[Diffie-Hellman Key Exchange]], [[ElGamal Encryption]], [[Digital Signature Scheme]], [[Symmetric Encryption]], [[Digital Certificate]], [[Public Key Infrastructure (PKI)]]
