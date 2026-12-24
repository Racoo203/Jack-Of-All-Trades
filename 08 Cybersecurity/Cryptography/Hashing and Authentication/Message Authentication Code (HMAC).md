---
title: "Message Authentication Code (HMAC)"
domain: "Cybersecurity"
course: "Cryptography"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 2, Cryptography Foundations"
unit: "Hashing and Authentication"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "CCNA Security v2.0, ch. 7; RFC 2104; FIPS 198-1"
tags: [cryptography, hash-functions, authentication]
---
## Definition
A **message authentication code (MAC)** is a tag $t=\mathrm{MAC}_k(m)$ that only someone with the secret key $k$ can compute. The receiver, who shares $k$, computes it again and compares. It gives **integrity and authentication of origin**.

**HMAC** builds it from a [[Cryptographic Hash Function]] $H$:
$$
\mathrm{HMAC}_k(m)=H\big((k\oplus opad)\,\Vert\,H((k\oplus ipad)\,\Vert\,m)\big),
$$
where $k$ is filled with zeros up to the block of $H$ (64 bytes in SHA-256), $ipad$ is the byte `36` repeated and $opad$ the byte `5c`.

## Properties
### Hash, MAC and signature
| | Key | Integrity | Authentication | Non-repudiation |
|---|---|---|---|---|
| Hash | none | accidental changes only | no | no |
| HMAC | shared secret | yes | yes, among those who share the key | no |
| Signature | private and public | yes | yes, before anybody | yes |

With HMAC the receiver could have made the tag too, so it proves nothing to a third party. For that a [[Digital Signature Scheme]] is needed.

<!-- ADDED: canonical, not in source notes -->
### Why two hashes
The obvious version $H(k\Vert m)$ is insecure with MD5, SHA-1 and SHA-256. These functions process the message in blocks, and the digest is the final internal state. Whoever knows $H(k\Vert m)$ can continue from there and compute $H(k\Vert m\Vert\text{padding}\Vert m')$ without knowing $k$. The outer hash of HMAC hides that state.

### Which hash
HMAC needs less than collision resistance, and that is why HMAC-MD5 and HMAC-SHA-1 have not fallen as their hashes did. Even so, new systems use SHA-256.

<!-- ADDED: canonical, not in source notes -->
### Two details of use
- **Compare in constant time** (`hmac.compare_digest`). A comparison that stops at the first different byte reveals through its duration how many are right.
- **Replay**: a valid tag stays valid. A message such as "pay 100" can be sent again, so a counter or a time is included in what is authenticated.

If the message is also encrypted, first encrypt and then authenticate the ciphertext, or use an authenticated mode ([[Block Cipher Modes of Operation]]).

## Examples
```python
import hmac, hashlib
tag = lambda m: hmac.new(b"k3y", m, hashlib.sha256).hexdigest()

tag(b"pay 100")[:16]   # '29dbea148645e264'
tag(b"pay 900")[:16]   # 'd7bb4146fa3a38e4'
```
Someone who intercepts the first message and changes the amount does not have the key, and cannot produce the second tag.

## See also
[[Cryptographic Hash Function]], [[Digital Signature Scheme]], [[IPsec]], [[Block Cipher Modes of Operation]], [[Information Security Properties]]
