---
title: "Public Key Infrastructure (PKI)"
domain: "Cybersecurity"
course: "Cryptography"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 2, Cryptography Foundations"
unit: "Public-Key Cryptography"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "CCNA Security v2.0, ch. 7; RFC 5280; RFC 6960 (OCSP); RFC 8555 (ACME)"
tags: [cryptography, pki, certificates]
---
## Definition
A **public key infrastructure (PKI)** is the set of people, policies, software and records that issue, distribute, check and revoke [[Digital Certificate|digital certificates]]. It answers the question that [[Public-Key Cryptography]] leaves open: whose key is this?

## Properties
### The pieces
| Piece | Role |
|---|---|
| **Certification authority (CA)** | signs certificates. Everyone trusts its public key |
| **Registration authority (RA)** | checks the identity of the applicant, and does not sign |
| **Certificate store** | the list of issued certificates |
| **Revocation service** | says which ones no longer count (CRL lists or OCSP queries) |
| **Trust store** | the root certificates installed in the system or the browser |

### Trust topologies
- **Single root**: one CA signs everything. It is simple, and a single point of failure.
- **Hierarchical**: a root CA signs intermediate CAs, and these sign the final certificates. The root key stays offline. If an intermediate one is compromised, only that branch is replaced. The web works like this.
- **Cross-certified**: independent CAs sign each other, so that two organisations trust each other.

### Chain of trust
The certificate of the server is signed by an intermediate one, and this one by the root. The client verifies each signature with the key of the next, until it reaches a root that it already has. The root signs itself, and it is trusted because it is *installed*, not because of the mathematics.

With $n$ levels, compromising any CA in the chain is enough to forge. Any of the 100 or more roots in a browser can sign for any domain. **Certificate transparency** reduces the risk: public certificates are recorded in open logs, where the owner of a domain can see those they did not request.

### Asking for a certificate
1. The applicant generates the key pair. The private key does not leave their machine.
2. They send a **request (CSR)** with the public key and the name, signed with the private key.
3. The RA checks the identity, and the CA signs.
4. The certificate is installed and renewed before it expires.

It can be automated with SCEP, common in network devices, or with ACME, common on the web.

### Standards
X.509 defines the format, and the PKCS family the containers and messages: PKCS #1 (RSA), #7 (signed messages), #10 (requests) and #12 (a file with key and certificate).

## Examples
**Two routers that authenticate each other** for a [[Virtual Private Network (VPN)]]. Each one gets the CA's certificate and its own signed by it. On connecting, they exchange certificates, verify the CA's signature and prove that they hold their private keys. With $n$ routers, $n$ certificates are enough, instead of the $n(n-1)/2$ shared passwords. If a router is stolen, its certificate is revoked and nothing changes on the others.

## See also
[[Digital Certificate]], [[Public-Key Cryptography]], [[Digital Signature Scheme]], [[Transport Layer Security (TLS)]], [[IPsec]], [[Cryptographic Key Management]]
