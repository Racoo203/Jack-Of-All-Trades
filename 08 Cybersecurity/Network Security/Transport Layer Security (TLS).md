---
title: "Transport Layer Security (TLS)"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 3, Network Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B course outline (SSL); CCNA Security v2.0, ch. 7; RFC 8446 (TLS 1.3); RFC 8996"
tags: [network-security, tls, protocols]
---
## Definition
**TLS** creates a secure channel over a transport connection. It gives confidentiality, integrity and authentication of the server, and optionally of the client. HTTPS is HTTP over TLS. **SSL** is its predecessor. The name is still used, although all its versions are broken and withdrawn.

## Properties
### The two parts
1. **Handshake**: agree on algorithms, agree on keys, authenticate.
2. **Record**: encrypt the data with those keys, with an authenticated symmetric cipher ([[Block Cipher Modes of Operation]]).

It is the hybrid scheme of [[Public-Key Cryptography]] in practice.

### Handshake of TLS 1.3
1. **Client**: random number, algorithms it accepts and a Diffie-Hellman value.
2. **Server**: random number, chosen algorithm and its Diffie-Hellman value. From here everything is encrypted. It sends its [[Digital Certificate]], **a signature over the whole conversation** and a confirmation.
3. **Client**: verifies the certificate and the signature, and sends its own confirmation, together with the first data.

It costs one round trip before the data, and version 1.2 needed two.

### What each step prevents
| Step | Without it |
|---|---|
| Certificate signed by a CA | anyone could say that they are the server |
| Signature with the private key | a copied certificate would be enough |
| The signature covers the conversation | someone could change the list of algorithms to force a weak one |
| Temporary Diffie-Hellman | a stolen key would open old recordings (forward secrecy) |

### Versions
| Version | State |
|---|---|
| SSL 2, SSL 3 | withdrawn |
| TLS 1.0, 1.1 | withdrawn in 2021 |
| TLS 1.2 | acceptable with good options |
| TLS 1.3 (2018) | recommended. It removed RC4, 3DES, CBC and the RSA key exchange |

### What remains visible
The addresses, the size and timing of the traffic, and normally the name of the site, which the client sends in clear in its first message.

It protects the *way*, and not the ends: the server sees everything.

### The most frequent mistake
Turning off the verification of the certificate "so that it works" (`verify=False`). The traffic is still encrypted, but nobody knows with whom. An own CA is added to the trust store instead.

## Examples
```python
import socket, ssl

ctx = ssl.create_default_context()             # verifies chain and name
ctx.minimum_version = ssl.TLSVersion.TLSv1_2
with socket.create_connection(("example.com", 443)) as s:
    with ctx.wrap_socket(s, server_hostname="example.com") as t:
        print(t.version(), t.cipher()[0])
```
A typical answer is `TLSv1.3 TLS_AES_256_GCM_SHA384`: version, cipher with authentication, and hash used to derive the keys.

## See also
[[Digital Certificate]], [[Public Key Infrastructure (PKI)]], [[Diffie-Hellman Key Exchange]], [[ECDH]], [[Symmetric Encryption]], [[IPsec]], [[Cryptographic Key Management]], [[Man-in-the-Middle Attack]]
