---
title: "Stream Cipher"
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
source_ref: "CCNA Security v2.0, ch. 7; RFC 8439 (ChaCha20-Poly1305); RFC 7465 (RC4 prohibited in TLS)"
tags: [cryptography, stream-cipher]
---
## Definition
A **stream cipher** expands a short key $k$ and a nonce $N$ into a long pseudorandom sequence $G(k,N)$ and combines it with the message:
$$
c=m\oplus G(k,N).
$$
It is the [[One-Time Pad]] with a generated sequence in place of a random one. It encrypts bit by bit or byte by byte, without waiting to fill a block.

## Properties
### Security is now computational
The key is shorter than the message, so perfect secrecy is impossible. What is asked of $G$ is that nobody with reasonable resources can tell its output from random bits.

### Same weaknesses as the pad
- Repeating $(k,N)$ repeats the sequence, and $c_1\oplus c_2=m_1\oplus m_2$.
- Flipping a bit of the ciphertext flips the same bit of the message. An authentication tag is needed ([[Message Authentication Code (HMAC)]]).

### The usual names
| Cipher | Where | State |
|---|---|---|
| A5/1 | GSM calls | broken |
| RC4 | WEP, early TLS | biased output, forbidden in TLS since 2015 |
| SEAL | Cisco devices, 160-bit key | rare |
| ChaCha20 | TLS 1.3, WireGuard, SSH | recommended |
| AES in CTR or GCM mode | almost everything | recommended |

RC4 belongs to a family by Ron Rivest (RC2, RC4, RC5, RC6) with keys of variable length. Of these only RC4 is a stream cipher, and new systems use none of them.

### Which one today
AES-GCM where the processor has AES instructions, and ChaCha20-Poly1305 where it does not, for example in small devices. ChaCha20 uses only additions, rotations and XOR, so its time does not depend on the data.

## Examples
**What went wrong in WEP**, the first protection of wireless networks: it used RC4 with a nonce of 24 bits. There are only $2^{24}\approx16.8$ million values. If they are chosen at random, a repetition is likely after about $1.25\sqrt{2^{24}}\approx5100$ packets, a few seconds of traffic. See [[Wireless Network Security]].

## See also
[[One-Time Pad]], [[Symmetric Encryption]], [[Block Cipher Modes of Operation]], [[Wireless Network Security]], [[Transport Layer Security (TLS)]]
