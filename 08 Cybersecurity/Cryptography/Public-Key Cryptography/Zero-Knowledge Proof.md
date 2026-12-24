---
title: "Zero-Knowledge Proof"
domain: "Cybersecurity"
course: "Cryptography"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 4, Blockchain"
unit: "Public-Key Cryptography"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B slides, Blockchain Pt. 2; Goldwasser, Micali and Rackoff (1989); Schnorr (1991); Boneh and Shoup, ch. 19 and 20"
tags: [cryptography, zero-knowledge, blockchain]
---
## Definition
A **zero-knowledge proof** lets a *prover* convince a *verifier* that a statement is true without revealing anything else. It must satisfy:

1. **Completeness**: if it is true and both follow the protocol, the verifier accepts.
2. **Soundness**: if it is false, a prover who cheats is accepted only with small probability.
3. **Zero knowledge**: the verifier learns nothing that they could not have calculated alone.

## Properties
### The cave
A ring-shaped cave with a door at the back that opens with a word. Peggy enters by a path, left or right, without Victor seeing her. Victor calls out the side by which he wants her to come out. If she knows the word, she always can. If not, only when she had entered by that side: ½. After $n$ rounds, she deceives with probability $2^{-n}$: with 20, less than one in a million.

Victor does not learn the word. Nor can he convince others with a video: Peggy and he could have agreed on the sides. That idea is the formal definition of zero knowledge.

### How "learns nothing" is defined
There must be a **simulator** that, *without* the secret, produces conversations indistinguishable from the real ones. If anyone can manufacture them, seeing them teaches nothing.

### Schnorr's protocol
<!-- ADDED: canonical, not in source notes -->
Peggy proves that she knows $x$ with $y=g^x\bmod p$ ([[Discrete Logarithm Problem]]), where $g$ has prime order $q$.

1. Peggy chooses random $r$ and sends $t=g^r$.
2. Victor sends a random challenge $c$.
3. Peggy answers $s=r+cx\bmod q$.
4. Victor checks $g^s=t\,y^c$.

*Completeness.* $g^s=g^{r+cx}=g^r(g^x)^c=t\,y^c$.

*Soundness.* If with the same $t$ she could answer two challenges $c\ne c'$, then $x=\frac{s-s'}{c-c'}\bmod q$ would be calculated: she knows $x$. Whoever does not know it can prepare for a single challenge, and is right with probability $1/q$.

*Zero knowledge (with an honest verifier).* The simulator chooses $c$ and $s$ first, and calculates $t=g^sy^{-c}$. The triple has the same distribution as a real one. $\blacksquare$

What makes it a proof is the **order**: the challenge comes *after* $t$.

> [!warning] Never repeat $r$
> With two answers with the same $r$, anyone calculates $x$ by the same formula of soundness. It is the error that reveals the key in signatures such as [[ECDSA]].

### Without conversation
Fiat and Shamir replace the challenge by a hash, $c=H(g,y,t,\text{message})$. No one can choose $t$ knowing $c$. The result is a signature, and any person can verify it. This is what is used in blockchains.

### General proofs
Any calculation that can be verified in reasonable time admits a proof of this type. **zk-SNARK**: a few hundred bytes and fast verification, although some versions need an initial configuration whose secret must be destroyed. **zk-STARK**: without that configuration and only with hashes, but larger. In all, *generating* the proof is expensive.

### Uses
- "I am over 18" without giving the date of birth.
- "I have enough balance" without saying how much, the example of the class.
- **Rollups**: one proof certifies thousands of transactions, and the chain only verifies it. Here what matters is that it is short, more than the secret.

### What it does not prove
That the *input* is true. It proves that the committed figure is greater than the price, and not that the figure corresponds to reality. That requires a signature from someone trusted.

## Examples
**By hand.** $p=23$, $q=11$, $g=2$. The secret is $x=7$, so $y=2^7\equiv13$. With $r=5$, $t=2^5\equiv9$. Victor asks for $c=3$. $s=5+21=26\equiv4\pmod{11}$. Check: $2^4=16$ and $9\cdot13^3\equiv9\cdot12\equiv16$.

**Whoever does not know the secret:**

```python
import random
p, q, g = 23, 11, 2                    # g has order q modulo p. Toy sizes
x = 7; y = pow(g, x, p)                # x secret, y public

def honest():
    r = random.randrange(q); t = pow(g, r, p)
    c = random.randrange(q)            # chosen by the verifier after seeing t
    return t, c, (r + c*x) % q

def cheat():                           # does not know x: guesses the challenge
    g_c, s = random.randrange(q), random.randrange(q)
    t = pow(g, s, p) * pow(y, -g_c, p) % p
    return t, random.randrange(q), s

ok = lambda t, c, s: pow(g, s, p) == t * pow(y, c, p) % p
random.seed(0); n = 20_000
print(y, sum(ok(*honest()) for _ in range(n))/n, round(sum(ok(*cheat()) for _ in range(n))/n, 3))
# 13 1.0 0.091
```

It prints $y$, the success of the honest one and that of the cheat: $0.091=1/11$. With $q$ of 256 bits it would be $2^{-256}$.

## See also
[[Discrete Logarithm Problem]], [[Digital Signature Scheme]], [[Cryptographic Hash Function]], [[Blockchain]], [[Merkle Tree]], [[Public-Key Cryptography]]
