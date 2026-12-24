---
title: "Classical Ciphers"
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
source_ref: "CCNA Security v2.0, ch. 7; Singh, The Code Book"
tags: [cryptography, history, substitution]
---
## Definition
**Classical ciphers** work on letters, by hand or with simple machines. There are two basic operations:

- **Substitution**: each letter is replaced by another. The positions stay.
- **Transposition**: the letters stay the same and their order changes.

They offer no security today. Their two ideas survive inside modern ciphers such as the [[Advanced Encryption Standard (AES)]].

## Properties
Number the letters $A=0,\dots,Z=25$.

### Caesar and monoalphabetic substitution
Caesar shifts every letter: $E_k(x)=x+k \bmod 26$ and $D_k(y)=y-k\bmod 26$. It has 25 useful keys. A general substitution uses any permutation of the alphabet, $26!\approx4\cdot10^{26}$ keys, but the letter frequencies survive and reveal it ([[Cryptanalysis]]).

### Vigenère
The key is a word $k_0\dots k_{m-1}$, repeated along the message:
$$
E(x_i)=x_i+k_{i\bmod m}\pmod{26}.
$$
The same letter is encrypted in $m$ different ways, which flattens the frequencies. Once $m$ is known, though, the letters in positions $i,i+m,i+2m,\dots$ all have the same shift, and they are $m$ separate Caesar ciphers. The length $m$ is found from repeated fragments (Kasiski) or from the index of coincidence.

If the key is as long as the message, random and used once, it becomes the [[One-Time Pad]].

### Transposition
In the **rail fence** cipher the text is written in a zigzag over some rows and read row by row. In the columnar version it is written in rows and read by columns in the order given by a key. The letter frequencies are those of the language, which tells the analyst that it is a transposition.

### Enigma
A substitution machine with rotors that turn at every key press, so the alphabet changes with each letter. Polish cryptanalysts broke the first versions in the 1930s, and the British continued at Bletchley Park. Two weaknesses helped: a letter was never encrypted as itself, and messages contained predictable phrases, which is a known-plaintext attack. Operators' habits mattered as much as the design.

<!-- ADDED: canonical, not in source notes -->
### Confusion and diffusion
Shannon's names for what a good cipher needs. **Confusion**: the relation between key and ciphertext is complicated (from substitution). **Diffusion**: each symbol of the plaintext affects many of the ciphertext (from transposition). Neither operation alone is enough. Modern ciphers alternate both for many rounds.

## Examples
- Caesar with $k=3$: `HELLO` becomes `KHOOR`.
- Vigenère with key `LEMON`: `ATTACKATDAWN` becomes `LXFOPVEFRNHR`. The two T of `ATTACK` give X and F.
- Rail fence with 2 rows: `ATTACK` is written A.T.C / .T.A.K and read `ATCTAK`.

## See also
[[Cryptanalysis]], [[One-Time Pad]], [[Symmetric Encryption]], [[Advanced Encryption Standard (AES)]], [[Congruence Relation]], [[Permutation and Cycle Notation]]
