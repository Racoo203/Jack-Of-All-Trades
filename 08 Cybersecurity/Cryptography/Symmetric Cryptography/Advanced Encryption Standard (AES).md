---
title: "Advanced Encryption Standard (AES)"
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
source_ref: "CCNA Security v2.0, ch. 7; FIPS 197"
tags: [cryptography, block-cipher]
---
## Definition
**AES** is the standard symmetric block cipher. It has blocks of 128 bits and keys of 128, 192 or 256 bits, with 10, 12 or 14 rounds. NIST chose the Rijndael algorithm among 15 candidates in an open competition that began in 1997, and published it as a standard in 2001.

## Properties
<!-- ADDED: canonical, not in source notes -->
### One round
The block is a $4\times4$ table of bytes. Each round applies:

1. **SubBytes**: each byte is replaced through a fixed table. It is the only non-linear step (*confusion*).
2. **ShiftRows**: row $i$ is rotated $i$ positions.
3. **MixColumns**: each column is multiplied by a fixed matrix (*diffusion*).
4. **AddRoundKey**: XOR with the subkey of the round.

There is one more AddRoundKey at the start, and the last round leaves out MixColumns. All the steps are invertible. Unlike DES it is not a Feistel network: the whole block changes in each round.

<!-- ADDED: canonical, not in source notes -->
### The algebra inside
Bytes are elements of the field $\mathbb F_{2^8}$, polynomials over $\mathbb F_2$ modulo $x^8+x^4+x^3+x+1$. The table of SubBytes is $b\mapsto b^{-1}$ in that field (with $0\mapsto0$), followed by an affine map. Inversion is very far from linear, which defends against linear and differential cryptanalysis.

### Avalanche
Changing one bit of the message or the key changes about half of the bits of the output. After two rounds every byte depends on all the bytes of the block.

### Compared with DES
| | DES | 3DES | AES |
|---|---|---|---|
| Key (bits) | 56 | 168, strength about 112 | 128, 192, 256 |
| Block (bits) | 64 | 64 | 128 |
| Rounds | 16 | 48 | 10, 12, 14 |
| Speed | medium | slow | fast, with instructions in the processor |
| Today | broken | withdrawn | recommended |

### Security
The best known attack on the complete cipher is only slightly better than brute force ($2^{126.1}$ for AES-128), and irrelevant in practice. The real failures come from the mode ([[Block Cipher Modes of Operation]]), from the keys ([[Cryptographic Key Management]]) or from implementations that leak time.

A quantum computer with Grover's algorithm would reduce the search to the square root, $2^{64}$ steps for AES-128 and $2^{128}$ for AES-256. That is why 256 bits is advised for data that must stay secret for decades.

## Examples
**The test vector of the standard.** With key `000102…0f` and message `00112233445566778899aabbccddeeff` the output is `69c4e0d86a7b0430d8cdb78070b4c55a`. Changing the last bit of the first byte of the message changes **62 of the 128 bits** of the output.

## See also
[[Symmetric Encryption]], [[Data Encryption Standard (DES)]], [[Block Cipher Modes of Operation]], [[Classical Ciphers]], [[Cryptographic Key Management]], [[Transport Layer Security (TLS)]]
