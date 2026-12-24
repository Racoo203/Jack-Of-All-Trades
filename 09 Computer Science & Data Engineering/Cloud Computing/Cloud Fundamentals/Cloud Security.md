---
title: "Cloud Security"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Security and compliance"
unit: "Cloud Fundamentals"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud Computing module page (security and compliance); clase3.ipynb; Microsoft Learn, Shared responsibility in the cloud and Azure SQL firewall rules"
tags: [cloud-computing, cloud-fundamentals, security]
---
## Definition
Security in the cloud follows a **shared responsibility** model. The provider protects the infrastructure *of* the cloud (buildings, hardware, physical network). The customer protects what is put *in* it: data, identities and configuration, in every service model ([[Cloud Service Models]]).

## Properties
### Identity comes first
Most services can be reached from anywhere, so who is asking matters more than from where. The principles of [[Access Control]] apply (least privilege, deny by default), with roles assigned at a level of the [[Azure Resource Hierarchy]]. Two more ideas are typical of the cloud:
- **Defence in depth**: several independent barriers (network, identity, encryption, monitoring), so that one failure is not enough.
- **Zero trust**: being inside the network proves nothing. Every request is authenticated.

### Keys in Azure
The general rules are in [[Secrets Management]]. In Azure they become two services:
- **Azure Key Vault** keeps keys and passwords, with permissions and a record of who read them.
- A **managed identity** removes the password. Azure gives the application its own identity, and a role gives it access to the database or the vault. There is nothing to leak.

> [!warning] The class notebook writes the database password in a cell
> It is a practice server, and the next lines, commented out, read it from a separate file. In a real project use the vault or the managed identity.

### The network
A database should not accept connections from the whole internet. In Azure SQL the option "Allow Azure services" also admits resources of *other customers*, so the login is then the only barrier. Better options are rules for specific addresses or a private endpoint.

### Encryption
- **In transit**: TLS between client and service.
- **At rest**: the stored files are encrypted. It protects from a stolen disk, and not from someone who has permission to read.

The mathematics is in [[RSA Cryptosystem]], [[Diffie-Hellman Key Exchange]] and [[Digital Signature Scheme]].

### Tools and compliance
**Microsoft Defender for Cloud**, formerly Azure Security Center, reviews the configuration and points out risks. **Azure Policy** forbids or requires settings, such as "no public databases".

That Azure holds a certification (ISO 27001, for example) covers *its* part. The application built on it does not inherit it. With personal data there are also legal duties: [[Data Ethics and Privacy]].

## Examples
Reading a secret without having any key in the code. The same line works on a laptop, with the user's `az login`, and in Azure, with the managed identity:

```python
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

client = SecretClient("https://kv-churn-dev.vault.azure.net", DefaultAzureCredential())
password = client.get_secret("sql-password").value
```

**Review of a small project**: is any database open to every address? Which identities are Owner, and do they need it? Are there keys in the repository or in the output of a notebook? Does anybody receive the alerts?

## See also
[[Access Control]], [[Secrets Management]], [[System Hardening]], [[Cloud Service Models]], [[Azure Resource Hierarchy]], [[Azure SQL Database]], [[Data Ethics and Privacy]], [[Transport Layer Security (TLS)]], [[Firewall]]
