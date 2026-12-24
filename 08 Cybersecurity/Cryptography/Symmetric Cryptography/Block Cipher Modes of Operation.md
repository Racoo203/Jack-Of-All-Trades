---
title: "Block Cipher Modes of Operation"
domain: "Cybersecurity"
course: "Cryptography"
unit: "Symmetric Cryptography"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "NIST SP 800-38A and 800-38D; Katz and Lindell, ch. 3 and 5"
tags: [cryptography, block-cipher, authenticated-encryption]
---
## Definition
A block cipher $E_k$ encrypts one block of fixed size. A **mode of operation** says how to use it for a message of many blocks $m_1,m_2,\dots$

## Properties
### The main modes
| Mode | Encryption | Remarks |
|---|---|---|
| ECB | $c_i=E_k(m_i)$ | equal blocks give equal ciphertexts: do not use |
| CBC | $c_i=E_k(m_i\oplus c_{i-1})$, $c_0=IV$ | random IV, needs padding, not parallel |
| CTR | $c_i=m_i\oplus E_k(N\Vert i)$ | becomes a [[Stream Cipher]], parallel, no padding |
| GCM | CTR plus an authentication tag | the usual choice |

### Why ECB fails
It is deterministic block by block, so repetitions in the message are visible in the ciphertext. In an uncompressed image the outline survives.

### Decryption in CBC
$D_k(c_i)\oplus c_{i-1}=m_i\oplus c_{i-1}\oplus c_{i-1}=m_i$. An error in $c_i$ damages block $i$ completely and one bit of block $i+1$.

### The nonce must not be repeated
In CTR and GCM, repeating the nonce $N$ with the same key repeats the sequence, and we are back at the [[One-Time Pad]] used twice: $c\oplus c'=m\oplus m'$. In GCM it also reveals the authentication key. A counter or a random value of 96 bits is used, and the key is changed long before $2^{32}$ random nonces.

### Authenticated encryption
ECB, CBC and CTR hide the message and do not protect it from changes. In CBC, a server that answers differently when the padding is wrong lets an attacker decrypt everything, byte by byte (padding oracle). The solution is **AEAD**, *authenticated encryption with associated data*: GCM, or ChaCha20-Poly1305. It returns a ciphertext and a tag, and refuses to decrypt if either changed. It is the only kind that [[Transport Layer Security (TLS)]] 1.3 accepts.

## Examples
Three equal blocks (`A` 48 times) with AES-128 and the same key. First four bytes of each ciphertext block:

| Mode | Block 1 | Block 2 | Block 3 |
|---|---|---|---|
| ECB | `dd4b1a0b` | `dd4b1a0b` | `dd4b1a0b` |
| CBC, zero IV | `dd4b1a0b` | `0fdbc4e2` | `ec79110a` |

The first block of CBC coincides with ECB because the IV is zero. In real use a random IV prevents it.

## See also
[[Advanced Encryption Standard (AES)]], [[Symmetric Encryption]], [[Stream Cipher]], [[One-Time Pad]], [[Message Authentication Code (HMAC)]], [[Transport Layer Security (TLS)]]
