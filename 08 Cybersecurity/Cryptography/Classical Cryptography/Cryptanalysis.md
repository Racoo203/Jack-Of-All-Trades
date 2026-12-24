---
title: "Cryptanalysis"
domain: "Cybersecurity"
course: "Cryptography"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 2, Cryptography Foundations"
unit: "Classical Cryptography"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "CCNA Security v2.0, ch. 7; Katz and Lindell, Introduction to Modern Cryptography, 3e, ch. 1 and 3"
tags: [cryptography, cryptology, attack-models]
---
## Definition
**Cryptology** has two halves. **Cryptography** designs methods to protect information. **Cryptanalysis** studies how to defeat them without the key.

A cipher turns **plaintext** into **ciphertext** with a **key**: $c=E_k(m)$ and $m=D_k(c)$.

## Properties
### The secret is in the key
**Kerckhoffs's principle**: a system must be secure even if everything about it is public, except the key. Algorithms leak, are reverse engineered and are hard to replace. A key can be changed in seconds. Public algorithms are also examined by many people who try to break them, which is the only evidence of strength there is.

### What the attacker has
| Attack | The attacker |
|---|---|
| Brute force | tries every key |
| Ciphertext only | has only ciphertexts |
| Known plaintext | has some pairs of plaintext and ciphertext |
| Chosen plaintext | obtains the ciphertext of messages they choose |
| Chosen ciphertext | obtains the decryption of ciphertexts they choose |
| Meet in the middle | works from both ends of a double encryption and looks for a match |

Each of the four middle rows gives the attacker more than the one before. A modern cipher must resist all of them. This is not paranoia: a web server encrypts text sent by strangers all day.

### Brute force and key length
A key of $k$ bits has $2^k$ values, and on average half of them are tried. At $10^{9}$ keys a second, $2^{56}$ takes 834 days on one machine, and an afternoon on a thousand. At $10^{18}$ keys a second, $2^{128}$ takes about $10^{13}$ years. One more bit doubles the work.

A large key space is necessary and not sufficient: simple substitution has $26!\approx2^{88}$ keys and falls in minutes to letter counts ([[Classical Ciphers]]).

### Meet in the middle
Encrypting twice, $c=E_{k_2}(E_{k_1}(m))$, seems to double the key length. With one known pair $(m,c)$, compute $E_{k_1}(m)$ for all $k_1$, store the results, and compute $D_{k_2}(c)$ for all $k_2$ until one is in the table. The cost is about $2\cdot2^{k}$ operations and $2^k$ memory, instead of $2^{2k}$. That is why there is a triple DES and not a double one ([[Data Encryption Standard (DES)]]).

<!-- ADDED: canonical, not in source notes -->
### In practice the mathematics is rarely what breaks
Systems fail through repeated nonces, weak random numbers, leaked keys, unauthenticated ciphertexts, or time measurements. The standard advice is never to design or implement one's own cipher, and to use a library that is reviewed.

## Examples
**Letter frequencies.** English text has a lot of E (about 12.7%), T (9.1%) and A (8.2%). Substitution hides *which* letter is which and leaves the frequencies intact. The **index of coincidence**, the probability that two random letters of a text are equal, is $\sum p_i^2\approx0.065$ for English and $1/26\approx0.038$ for uniform letters. A ciphertext near 0.065 was encrypted with one alphabet, and one near 0.038 with several.

## See also
[[Classical Ciphers]], [[Symmetric Encryption]], [[One-Time Pad]], [[Block Cipher Modes of Operation]], [[Cryptographic Hash Function]], [[Shannon entropy]]
