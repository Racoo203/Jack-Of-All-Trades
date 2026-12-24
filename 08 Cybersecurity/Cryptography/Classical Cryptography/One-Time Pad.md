---
title: "One-Time Pad"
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
source_ref: "CCNA Security v2.0, ch. 7; Shannon, Communication Theory of Secrecy Systems (1949); Katz and Lindell, ch. 2"
tags: [cryptography, perfect-secrecy, proof]
---
## Definition
In the **one-time pad** (Vernam cipher) the key is a random string as long as the message, and it is combined with it bit by bit with exclusive or:
$$
c=m\oplus k,\qquad m=c\oplus k,\qquad k\text{ uniform on }\{0,1\}^{\ell}.
$$
Decryption works because $k\oplus k=0$. The key is used for *one* message.

## Properties
<!-- ADDED: canonical, not in source notes -->
### Perfect secrecy
The ciphertext gives no information about the message: $P(M=m\mid C=c)=P(M=m)$.

**Proof.** For any $m$ and $c$ there is exactly one key that takes $m$ to $c$, namely $k=m\oplus c$. So $P(C=c\mid M=m)=2^{-\ell}$, whatever $m$ is. Then $P(C=c)=2^{-\ell}$ too, and by [[Bayes' theorem]]
$$
P(M=m\mid C=c)=\frac{2^{-\ell}P(M=m)}{2^{-\ell}}=P(M=m).\ \blacksquare
$$
It holds against unlimited computing power. Trying all the keys produces *every* message of that length, with no hint of which is the true one.

<!-- ADDED: canonical, not in source notes -->
### The price is unavoidable
Shannon also proved that perfect secrecy needs at least as many keys as messages. If there were fewer, decrypting $c$ with all the keys would leave out some message, and the attacker would learn that it was not sent. So the key cannot be shorter than the message. Whoever can deliver such a key safely could often deliver the message.

### Never use it twice
If two messages share a key,
$$
c_1\oplus c_2=(m_1\oplus k)\oplus(m_2\oplus k)=m_1\oplus m_2,
$$
and the key has disappeared. Two texts combined in this way can be separated with guesses of common words.

<!-- ADDED: canonical, not in source notes -->
### No integrity
Flipping a bit of $c$ flips the same bit of $m$. An attacker who knows that a certain position says "100" can change it to "900" without the key. Secrecy and integrity are different goals: see [[Message Authentication Code (HMAC)]].

### What came of it
A [[Stream Cipher]] keeps the idea and replaces the random key by a sequence generated from a short key. The proof is lost and convenience is gained.

## Examples
$m=01001000$ (the letter H) and $k=11010110$ give $c=10011110$. With the key $k'=11011111$ the same ciphertext decrypts to $01000001$, the letter A. For every letter there is a key, and all are equally likely.

## See also
[[Stream Cipher]], [[Classical Ciphers]], [[Symmetric Encryption]], [[Bayes' theorem]], [[Shannon entropy]], [[Message Authentication Code (HMAC)]]
