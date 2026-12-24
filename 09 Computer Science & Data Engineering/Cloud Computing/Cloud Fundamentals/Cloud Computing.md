---
title: "Cloud Computing"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Introduction to cloud computing"
unit: "Cloud Fundamentals"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud Computing module page; Cloud1.ipynb; NIST SP 800-145"
tags: [cloud-computing, cloud-fundamentals]
---
## Definition
**Cloud computing** is renting computing resources (servers, storage, databases, software) over a network, on demand, and paying for what is used. The provider owns and runs the hardware.

The standard definition (NIST SP 800-145) asks for five characteristics. A hosted server that lacks them is just a remote server:

| Characteristic | Meaning |
|---|---|
| On-demand self-service | you create resources yourself, without asking a person |
| Broad network access | reachable over the network from ordinary devices |
| Resource pooling | many customers share the same hardware |
| Rapid elasticity | capacity grows and shrinks quickly, see [[Cloud Scalability]] |
| Measured service | use is metered, see [[Cloud Cost Management]] |

How much of the system the provider manages is a separate question: [[Cloud Service Models]].

## Properties
### Where the cloud runs
| Deployment model | Used by |
|---|---|
| Public | anyone; Azure, AWS, Google Cloud |
| Private | one organisation |
| Community | a group of organisations with shared requirements |
| Hybrid | two or more of the above, connected |

### Why pooling makes it cheaper
<!-- ADDED: canonical, not in source notes -->
Let $n$ customers have independent loads with mean $\mu$ and standard deviation $\sigma$. To cover its own load up to $z$ standard deviations, each one alone needs capacity $\mu+z\sigma$, so together they need $n\mu+zn\sigma$. The pooled load has mean $n\mu$ and standard deviation $\sqrt n\,\sigma$, so the provider needs only
$$
n\mu+z\sqrt n\,\sigma .
$$
The safety margin per customer falls from $z\sigma$ to $z\sigma/\sqrt n$. The argument needs *independence*: if everybody peaks on the same day, the margins add up again.

### Buying or renting
<!-- ADDED: canonical, not in source notes -->
Buying is a fixed cost paid in advance; renting is a variable cost. If a server costs $C$ to buy and own over its life of $T$ hours, and renting an equivalent one costs $c$ per hour, renting is cheaper when it is used less than
$$
u^*=\frac{C}{cT}
$$
of the time. Loads that are short, irregular or hard to predict favour the cloud. A constant load for years may not.

### What it does not solve
- The provider's failures become yours, and so does your internet connection.
- **Lock-in**: a system built on one provider's services is costly to move.
- Data leave the organisation, which can be a legal question ([[Data Ethics and Privacy]]).
- Security is shared and not delegated ([[Cloud Security]]).

## Examples
**Pooling.** With $\mu=10$ servers, $\sigma=4$ and $z=2$, a company alone needs 18. A hundred companies alone need 1,800; pooled they need $1000+2\cdot10\cdot4=1080$.

**Buy or rent.** Owning a machine costs 6,000 over three years (26,280 hours) and renting it costs 0.50 per hour. Then $u^*=6000/(0.5\cdot26280)\approx46\%$. Training a model four hours a day uses it 17% of the time, so renting wins.

## See also
[[Cloud Service Models]], [[Azure Resource Hierarchy]], [[Cloud Scalability]], [[Cloud Cost Management]], [[Cloud Security]], [[Federated Learning]]
