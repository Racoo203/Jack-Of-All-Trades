---
title: "Man-in-the-Middle Attack"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 3, Security Assessment"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B slides 3.1.3; Boneh and Shoup, A Graduate Course in Applied Cryptography, ch. 21"
tags: [network-security, man-in-the-middle, authentication]
---
## Definition
In a **man-in-the-middle attack (MitM)** someone places themselves between two parties, and each believes that they are talking directly with the other. They can read, alter, or block the messages.

It has two parts that should not be confused: **placing oneself** on the path, and **being believed**. The network makes the first easy. Cryptography must prevent the second.

## Properties
### Ways of placing oneself
| Way | Range |
|---|---|
| [[ARP Spoofing]] | local network |
| False Wi-Fi access point with a known name | whoever connects |
| False DNS answers | whoever asks |
| False routes (BGP) | whole networks |
| Being the provider, or the proxy of the company | their users |

### Encrypting is not enough
Against [[Diffie-Hellman Key Exchange]] without authentication: $A$ sends $g^a$, and $E$ intercepts it and sends $g^{e}$ to $B$. It does the same in the other direction. $A$ and $E$ share $g^{ae}$, and $E$ and $B$ share $g^{be}$. $E$ decrypts, reads, and encrypts again. Both parties have a perfect encrypted channel, *with the wrong person*.

What fails is not the secrecy but the **authentication**: nothing links $g^a$ with $A$. The solution is to sign the exchange, and that the key of the signature is known by another route: a [[Digital Certificate]] of a [[Public Key Infrastructure (PKI)]], a key learned beforehand, or comparing a number in person (as Signal does).

### Session hijacking
**TCP hijacking** takes over a connection *already* established. On the path one sees the sequence numbers and can insert data. Off the path they have to be guessed, and that is why they start at random. At a higher level, whoever steals the session cookie does not need a password or a second factor: they are already inside.

### Downgrading
The attacker responds to the first request by HTTP and never offers HTTPS (*SSL stripping*). **HSTS** prevents it: the browser remembers that this site is only HTTPS.

### Defence
- TLS with verified certificates, and **not accepting the warning**. That warning is exactly what one would see in an attack.
- HSTS, Secure and HttpOnly cookies.
- Passkeys: the signature includes the domain, and that of a false page does not serve for the true one ([[Social Engineering]]).
- SSH: check the fingerprint the first time. If it changes, find out why.
- [[Virtual Private Network (VPN)]] on networks of others. It moves the trust to the provider.

## Examples
**With small numbers.** $p=23$, $g=5$. $A$ chooses $a=6$ and sends $5^6\equiv8$. $B$ chooses $b=15$ and sends $5^{15}\equiv19$. $E$ chooses $e=3$ and gives both $5^3\equiv10$.

- $A$ calculates $10^6\equiv6$, and $E$ calculates $8^3\equiv6$.
- $B$ calculates $10^{15}\equiv5$, and $E$ calculates $19^3\equiv5$.

$E$ has the two keys, 6 and 5. $A$ and $B$ would discover it if they compared theirs, since without $E$ both would have had 2.

## See also
[[ARP Spoofing]], [[Diffie-Hellman Key Exchange]], [[Transport Layer Security (TLS)]], [[Digital Certificate]], [[Public Key Infrastructure (PKI)]], [[Wireless Network Security]], [[Information Security Properties]]
