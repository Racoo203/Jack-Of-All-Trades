---
title: "Merkle Tree"
domain: "Cybersecurity"
course: "Cryptography"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 4, Blockchain"
unit: "Hashing and Authentication"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B slides, Blockchain Pt. 2; Merkle (1987); Nakamoto (2008), sections 7 and 8; RFC 9162 (Certificate Transparency)"
tags: [cryptography, hash-functions, blockchain, data-structures]
---
## Definition
A **Merkle tree** is a binary tree of hashes. Each leaf is the hash of one piece of data, and each internal node the hash of its two children:
$$
h_{\text{leaf}}=H(0\,\|\,d),\qquad h_{\text{node}}=H(1\,\|\,h_{\text{left}}\,\|\,h_{\text{right}}).
$$
The **root** summarises everything: it is a commitment to all the data, of a fixed size.

## Properties
### Changing any piece changes the root
*Proof.* Suppose two different lists of the same length with the same root. Go down from the root to a leaf where they differ. At the leaf the inputs are different, and at the root the hashes are equal. So at some level there are two *different* inputs with the same hash: a collision of $H$. If $H$ resists collisions ([[Cryptographic Hash Function]]), no one can find them. $\blacksquare$

### Short proof of inclusion
To prove that $d$ is in the tree, it is enough to give the **sibling** at each level. Whoever has the root recalculates upwards and compares. With $n$ leaves there are $\lceil\log_2n\rceil$ hashes:

| Leaves | Hashes | Bytes with SHA-256 |
|---|---|---|
| 1,024 | 10 | 320 |
| 1 million | 20 | 640 |
| 1,000 million | 30 | 960 |

With a single hash of the whole list, everything would have to be sent.

### Cost
Building costs $2n-1$ hashes. Changing a leaf, $\log_2n+1$. To compare two copies one goes down only through the branches that differ: with $k$ differences, about $k\log_2n$ hashes instead of $n$. Databases use it to synchronise replicas.

### Why the 0 and the 1
<!-- ADDED: canonical, not in source notes -->
Without them, an internal node could be presented as if it were data: the "data" $h_{\text{left}}\|h_{\text{right}}$ would have the same hash. The different prefix prevents the confusion.

Another detail: Bitcoin duplicates the last hash when the number is odd, so the lists $(a,b,c)$ and $(a,b,c,c)$ have the same root. It had to be corrected in the software (CVE-2012-2459).

### It does not prove absence
A normal tree does not show that something is *not* there. If the leaves are sorted, the two neighbours between which it would be can be shown.

### Uses
In a block of [[Bitcoin]] the header contains the root of its transactions. A light wallet downloads only the headers, of 80 bytes, and asks for the proof of its payment. Git, the public registers of certificates and file distribution systems use variants.

> [!warning] Course deck
> The slides say that the tree "compresses" the data. It does not store them: the root *summarises* them and they cannot be recovered from it. What is saved is what has to be transmitted in order to verify.

## Examples
Four transactions. $h_{12}=H(1\|h_1\|h_2)$, $h_{34}=H(1\|h_3\|h_4)$, root $=H(1\|h_{12}\|h_{34})$. To prove the third, one gives $h_4$ and $h_{12}$.

```python
import hashlib
H = lambda b: hashlib.sha256(b).digest()
leaf = lambda t: H(b"\0" + t)
node = lambda a, b: H(b"\1" + a + b)

def levels(tx):                                  # len(tx) must be a power of 2
    out = [[leaf(t) for t in tx]]
    while len(out[-1]) > 1:
        v = out[-1]
        out.append([node(v[i], v[i+1]) for i in range(0, len(v), 2)])
    return out

def proof(lv, i):                                # one sibling per level
    return [v[(i >> k) ^ 1] for k, v in enumerate(lv[:-1])]

def verify(t, i, path, root):
    h = leaf(t)
    for s in path:
        h = node(s, h) if i & 1 else node(h, s)
        i >>= 1
    return h == root

tx = [f"payment {i}".encode() for i in range(1024)]
lv = levels(tx); root = lv[-1][0]; p = proof(lv, 700)
print(len(p), verify(tx[700], 700, p, root), verify(b"payment 9999", 700, p, root))
# 10 True False
```

Ten hashes suffice to verify one payment among 1,024, and the false one is rejected.

## See also
[[Cryptographic Hash Function]], [[Blockchain]], [[Bitcoin]], [[Proof of Work]], [[Hashing Tables]], [[Zero-Knowledge Proof]]
