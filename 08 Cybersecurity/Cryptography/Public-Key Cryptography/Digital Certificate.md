---
title: "Digital Certificate"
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
source_ref: "CCNA Security v2.0, ch. 7; RFC 5280; CA/Browser Forum ballot SC-081v3 (2025)"
tags: [cryptography, pki, certificates]
---
## Definition
A **digital certificate** is a document that binds an identity to a public key and is signed by an authority that vouches for the link. The usual format is **X.509 v3**.

It contains the subject (for example, a domain name), its public key, the issuer, a serial number, the period of validity, the permitted uses, and the issuer's signature on all of it.

## Properties
### What is checked
On receiving a certificate, the client verifies that:
1. The issuer's signature is valid, with the issuer's public key ([[Digital Signature Scheme]]).
2. The issuer is trusted, directly or through a chain ([[Public Key Infrastructure (PKI)]]).
3. Today is within the period of validity.
4. The name is the one that was asked for.
5. It has not been revoked.
6. The other party **has the private key**. It proves so by signing something new in the conversation. The certificate is public, and showing it proves nothing.

### What it does not say
It says that the key belongs to `example.com`. It does not say that the company is honest or that the page is safe. Fraudulent pages have valid certificates too.

<!-- ADDED: canonical, not in source notes -->
### Kinds of validation
Domain validation proves control of the domain, is automatic and can be free. Organisation and extended validation also check legal documents. The encryption is the same.

<!-- ADDED: canonical, not in source notes -->
### Shorter and shorter lives
Revocation works badly in practice, so the maximum life of public web certificates is being reduced: 398 days until March 2026, 200 from then, 100 from March 2027 and 47 from March 2029. Renewing by hand stops being possible, and it is automated with the ACME protocol.

### Signed code
The same idea applies to programs. The publisher signs the file, and the system checks before running that it comes from them, that nobody has changed it, and that the publisher cannot deny it. Cisco devices, for example, check the signature of their own system image at start-up.

## Examples
Looking at the certificate of a site:

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```
A client that connects to `shop.example.com` accepts a certificate for `*.example.com`, and not one for `example.com` alone.

## See also
[[Public Key Infrastructure (PKI)]], [[Digital Signature Scheme]], [[Transport Layer Security (TLS)]], [[Public-Key Cryptography]], [[Cryptographic Hash Function]], [[Man-in-the-Middle Attack]]
