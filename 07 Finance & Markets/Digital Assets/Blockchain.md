---
title: "Blockchain"
domain: "Finance & Markets"
course: "Digital Assets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 9 - Blockchain and the Future of Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 9 slides; Nakamoto (2008), Bitcoin - a peer-to-peer electronic cash system; Narayanan et al., Bitcoin and Cryptocurrency Technologies (2016)"
tags: [big-data-in-finance, digital-assets, blockchain, distributed-systems]
---
## Definition
A **blockchain** is a ledger kept by many computers (*nodes*) as a sequence of blocks. Each block contains a set of transactions and the cryptographic hash of the previous block. A **consensus** rule decides which block is added next, so that no central bookkeeper is needed.

## Properties
### Building blocks
1. **Accounts**: a user controls coins through a private key. A transaction is authorised with a [[Digital Signature Scheme|digital signature]], and anyone can verify it with the public key.
2. **Hash links**: block $k$ stores $h_k=H(h_{k-1}\,\|\,\text{transactions}_k\,\|\,\dots)$ for a cryptographic hash function $H$.
3. **Consensus**: [[Proof of Work]] or [[Proof of Stake]].

### Why past records are hard to change
Changing a transaction in block $k$ changes $h_k$, which is stored in block $k+1$, so $h_{k+1}$ changes as well, and so on to the end of the chain. An attacker would have to rebuild every later block, and do so faster than the honest network extends the chain. "Immutable" thus means *very expensive to change*, not impossible.

### The double-spending problem
A digital file can be copied, so the same coin might be sent to two people. The ledger solves this by ordering transactions: only the first spend is valid. Consensus is really an agreement about order.

### Permissionless and permissioned
In a *permissionless* chain (Bitcoin, Ethereum) anyone can take part and read the data. In a *permissioned* chain the participants are known and selected. It is faster, but trust returns to those who control access.

### On-chain and off-chain data
- **On-chain**: transactions, balances, contract code and logs, block information. In public chains these are open to everyone. Addresses are pseudonyms, and analysis can often link them to people.
- **Off-chain**: everything else, such as prices or weather. A blockchain cannot fetch it. **Oracles** supply it to [[Smart Contract|smart contracts]].

### The trade-off
Public chains are said to face a trilemma between decentralisation, security and scale. Improving throughput with larger blocks makes it more expensive to run a node, and so reduces decentralisation.

### Who can read and who can write
<!-- ADDED: from MA2005B Cryptography and Security Applications -->
| Type | Reads | Writes and validates | Example |
|---|---|---|---|
| **Public** | anyone | anyone | Bitcoin, Ethereum |
| **Private** | authorised | one organisation | an internal network with Hyperledger Fabric |
| **Consortium** | members, or also others | several organisations, by agreement | trade finance among banks with Corda |
| **Hybrid** | part public and part not | one organisation decides which part | private records with their hash in a public chain |

### When it is worth it
<!-- ADDED: from MA2005B Cryptography and Security Applications -->
1. Is a shared record needed? If not, no.
2. Do *several* parties write? If only one does, a database.
3. Do they distrust each other, and is there no third party they all accept? If there is one, a database run by that party ([[Database Transaction]]).
4. Are they known? If they are, a consortium. If not, a public chain.
5. Must the data be erased some day? If they are personal, they should not be on the chain, not even encrypted. Only a hash with a random secret, if anything ([[Data Ethics and Privacy]]).

For most business cases the answer is a database.

### Security compared with a company network
<!-- ADDED: from MA2005B Cryptography and Security Applications -->
| | Company network | Public blockchain |
|---|---|---|
| Aim | confidentiality and integrity | integrity and availability |
| Protection | perimeter, permissions | copies and consensus |
| Denial of service | too many connections | filling the blocks, at the price of the fees |
| Error in the code | is corrected | stays in the [[Smart Contract]] |
| Lost password | is reset | the coins are lost |
| Abuse from inside | an employee with permissions | more than half of the power or of the stake |

> [!warning] Course deck
> Four statements to be corrected:
> - "The address is the public key." In Bitcoin and Ethereum it normally comes from a *hash* of it.
> - "The hash is encrypted with the private key to sign." Signing is not encrypting. It only resembles it in textbook RSA, and [[ECDSA]], the one Bitcoin uses, does nothing similar. RSA rests on factoring, and not on discrete logarithms.
> - "Data cannot be changed", and data are "encrypted". Changing is very expensive, not impossible. Public chains sign and hash. They do not encrypt.
> - Identical nodes are protected by the trust of the chain. They are not: one error in the software affects them all. That is why it is good that several different programs exist.

## Examples
Three blocks with toy hashes: block 1 has hash `a1`, block 2 stores `a1` and has hash `b7`, block 3 stores `b7`. If someone alters block 1, its hash becomes `f4`. Block 2 still says `a1`, so every node detects the mismatch and rejects the altered chain.

## See also
[[Proof of Work]], [[Proof of Stake]], [[Bitcoin]], [[Smart Contract]], [[Digital Signature Scheme]], [[Tokenization]], [[Cryptographic Hash Function]], [[Merkle Tree]], [[Byzantine Fault Tolerance]], [[Zero-Knowledge Proof]]
