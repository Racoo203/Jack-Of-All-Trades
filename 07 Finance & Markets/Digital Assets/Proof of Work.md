---
title: "Proof of Work"
domain: "Finance & Markets"
course: "Digital Assets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 9 - Blockchain and the Future of Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 9 slides; Nakamoto (2008), section 11"
tags: [big-data-in-finance, digital-assets, blockchain, consensus]
---
## Definition
**Proof of work (PoW)** is a consensus rule in which the right to add a block goes to whoever first finds a number (*nonce*) such that the hash of the block is below a target:
$$H(\text{block data}\,\|\,\text{nonce})<\text{target}.$$
The search is called **mining**. The winner receives newly created coins and the transaction fees.

## Properties
### Hard to find, easy to check
A good hash function behaves like a random number, so there is no better way than trying. If each attempt succeeds with probability $p$, the number of attempts is geometric with mean $1/p$. Verification needs one hash.

### Time between blocks
With very many attempts per second, blocks arrive approximately as a [[Poisson process]]. The waiting time is exponential, hence memoryless: having searched for nine minutes does not bring the next block closer. Bitcoin adjusts the target every 2,016 blocks so that the mean stays near ten minutes.

### Miners' shares
A miner with a fraction $q$ of the total computing power finds the next block with probability $q$.

<!-- ADDED: canonical, not in source notes -->
### Security: catching up from behind
An attacker with share $q<\tfrac12$ against honest miners with $p=1-q$ is $z$ blocks behind. Each new block changes the gap by $\pm1$. This is the [[Gambler's Ruin]] problem without an upper barrier, so
$$P(\text{ever catch up})=\left(\frac qp\right)^z.$$
Allowing for the blocks the attacker builds secretly while the merchant waits, Nakamoto obtains the probability of a successful double spend:

| $q$ | $z=1$ | $z=6$ |
|---|---|---|
| 0.10 | 0.2046 | 0.0002 |
| 0.30 | 0.6278 | 0.1321 |

With $q>\tfrac12$ the attacker always succeeds (the "51% attack").

### Costs and benefits
- **For**: attacking requires hardware and energy, bought outside the system.
- **Against**: high energy use, few transactions per second, and concentration of miners in large pools.

## Examples
A toy version in Python: find a nonce for which the double SHA-256 hash starts with three hexadecimal zeros. Then $p=16^{-3}$, and 4,096 attempts are expected.
```python
import hashlib

def h(text):
    return hashlib.sha256(hashlib.sha256(text.encode()).digest()).hexdigest()

nonce = 0
while not h(f"block 1|prev 00|tx root|{nonce}").startswith("000"):
    nonce += 1
print(nonce, h(f"block 1|prev 00|tx root|{nonce}")[:12])
```
Output: `2912 000fac12f899`. With four zeros the nonce found is 20,197 (65,536 expected).

## See also
[[Blockchain]], [[Proof of Stake]], [[Bitcoin]], [[Poisson process]], [[Gambler's Ruin]], [[Cryptographic Hash Function]], [[Byzantine Fault Tolerance]]
