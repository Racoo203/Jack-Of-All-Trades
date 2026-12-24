---
title: "Data Protection Techniques"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Proteccion de Datos"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "NIST SP 800-38G (format-preserving encryption); EU GDPR, art. 4(5)"
tags: [data-governance, privacy, security, encryption]
---
## Definition
Techniques to make a stolen or shared piece of data useless, or less dangerous, for someone who should not see it. The course names three:

- **Encryption** (*cifrado*): transforms the data with a key. Whoever has the key recovers it.
- **Masking or obfuscation** (*ofuscado*): replaces it with a partial or invented value. There is no way back.
- **Tokenization** (*tokenizado*): replaces it with a random code. The relation is kept in a separate, protected table (the *vault*).

| | Reversible | With what | Good for |
|---|---|---|---|
| Encryption | yes | key | storage, sending, backups |
| Masking | no | | screens, test data |
| Tokenization | yes | access to the vault | cards, identifiers used to join tables |
| Hash | no in theory | trying all the inputs | checking equality, integrity |

## Properties
### Two kinds of encryption
- **Symmetric** (AES): the same key encrypts and decrypts. Fast, for large volumes.
- **Asymmetric** ([[RSA Cryptosystem]], elliptic curves): a public key encrypts and a private one decrypts. Slow, so it is used to agree on or protect a symmetric key ([[Diffie-Hellman Key Exchange]]).

### Three moments
| State | Protection | Does not protect against |
|---|---|---|
| In transit | TLS | whoever controls one of the ends |
| At rest | encrypted disk or database | whoever has a valid user: the database decrypts for them |
| In use | trusted hardware, homomorphic encryption | expensive and little used |

Encryption at rest is for a stolen disk or a lost backup. Against a stolen password, what helps is [[Access Control]] and encrypting the most delicate columns separately.

### The problem moves to the key
Encrypted data with the key next to it are not protected. **Envelope encryption** encrypts each file with its own data key, and these keys with a master key that never leaves a key service. Changing the master key requires encrypting only the small keys again, and not the terabytes ([[Secrets Management]]).

### Hashing an identifier does not make it anonymous
A hash cannot be inverted, but inputs can be *tried*. There are at most $10^{10}$ phone numbers with 10 digits. A graphics card calculates more than $10^{9}$ SHA-256 hashes a second, so the complete table is ready in seconds. With a secret key (**HMAC**) this is not possible without the key, and the result is still a pseudonym.

### Pseudonymous is not anonymous
If someone can reverse the change, with a key, a table or additional information, the data are **pseudonymised** and the law still applies. They are anonymous only if nobody can reasonably identify the person, also by combining columns ([[k-Anonymity]], [[Differential Privacy]]).

### Consistency
To join two tables after protecting them, the same value must always give the same token. The price is that frequencies remain visible: if a token appears in 30% of the rows, it is easy to guess which city it is. Use different tokens for each recipient, so that they cannot join their copies.

## Examples
```python
import hashlib, hmac, secrets

vault = {}                                   # in reality, a separate and protected database
def tokenize(value):
    return vault.setdefault(value, "tok_" + secrets.token_hex(8))

def mask_card(number):
    return "*" * (len(number) - 4) + number[-4:]

def pseudonym(value, key: bytes):
    return hmac.new(key, value.encode(), hashlib.sha256).hexdigest()[:16]
```
`mask_card("4111111111111111")` gives `************1111`. The front desk sees that and can confirm the card with the member. The payment system uses the token. Only the payment provider has the number.

**Test data.** Copying production into the test environment and masking the names is not enough: dates and postcodes remain. It is safer to generate synthetic data, and to check that no real row was reproduced.

## See also
[[Sensitive Data Classification]], [[Secrets Management]], [[Access Control]], [[RSA Cryptosystem]], [[k-Anonymity]], [[Differential Privacy]], [[Data Ethics and Privacy]], [[Symmetric Encryption]]
