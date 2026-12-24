---
title: "Data Encryption Standard (DES)"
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
source_ref: "CCNA Security v2.0, ch. 7; FIPS 46-3; NIST SP 800-67r2 (withdrawn 2024)"
tags: [cryptography, block-cipher, legacy]
---
## Definition
**DES** (1977) is a block cipher with blocks of 64 bits and a key of 56 bits, written as 64 with 8 parity bits. It has 16 rounds with a Feistel structure. Its key is too short and it must not be used. **3DES** applies it three times.

## Properties
<!-- ADDED: canonical, not in source notes -->
### Feistel structure
The block is split into halves $(L_0,R_0)$, and each round $i$ uses a subkey $k_i$ derived from the key:
$$
L_{i}=R_{i-1},\qquad R_i=L_{i-1}\oplus f(R_{i-1},k_i).
$$
It is inverted without inverting $f$: $R_{i-1}=L_i$ and $L_{i-1}=R_i\oplus f(L_i,k_i)$. So decryption is the same circuit with the subkeys in reverse order.

### The key is too short
There are $2^{56}\approx7.2\cdot10^{16}$ keys. In 1998 a purpose-built machine found one in under three days, and today it is cheaper. The design itself aged well. The size did not.

### Weak keys
For four keys all the subkeys are equal. Then encryption and decryption coincide and $E_k(E_k(m))=m$. In hexadecimal, with parity:

`0101010101010101`, `FEFEFEFEFEFEFEFE`, `E0E0E0E0F1F1F1F1`, `1F1F1F1F0E0E0E0E`

<!-- CORRECTED: original said the first weak key is "alternating ones and zeros" and the second "alternating F and E"; changed because the digits shown include parity bits: the 56 effective bits are all zeros in the first and all ones in the second -->
Without the parity bits, the first is all zeros and the second all ones. Four in $2^{56}$ is improbable at random, and generators simply reject them.

### Triple DES
$$
c=E_{k_3}(D_{k_2}(E_{k_1}(m))).
$$
The decryption in the middle makes it compatible: with $k_1=k_2=k_3$ it is plain DES. With three keys there are 168 bits, but [[Cryptanalysis|meet in the middle]] lowers the strength to about 112. Double DES would only have had about 57.

### Why 3DES is retired as well
<!-- CORRECTED: original said 3DES is "a more trusted choice" than AES because it has been analysed for longer; changed because NIST disallowed 3DES for encryption after 2023, while AES has withstood more than 25 years of public analysis -->
NIST disallowed it for encryption after 31 December 2023. There are two reasons. It is slow, with 48 rounds in software. And its block is only 64 bits: after about $2^{32}$ blocks (32 GiB) with one key, two equal ciphertext blocks are expected and leak information about the plaintext (the Sweet32 attack). Use the [[Advanced Encryption Standard (AES)]].

## Examples
Checking a weak key and a normal one with `pycryptodome`:

```python
from Crypto.Cipher import DES

def twice(hex_key, m=b"8 bytes!"):
    c = DES.new(bytes.fromhex(hex_key), DES.MODE_ECB)
    return c.encrypt(c.encrypt(m)) == m

twice("0101010101010101"), twice("0123456789ABCDEF")   # (True, False)
```

## See also
[[Advanced Encryption Standard (AES)]], [[Symmetric Encryption]], [[Block Cipher Modes of Operation]], [[Cryptanalysis]], [[Cryptographic Key Management]]
