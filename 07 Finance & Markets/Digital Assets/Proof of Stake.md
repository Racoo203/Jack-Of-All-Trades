---
title: "Proof of Stake"
domain: "Finance & Markets"
course: "Digital Assets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 9 - Blockchain and the Future of Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 9 slides; Ethereum documentation (ethereum.org), Proof-of-stake"
tags: [big-data-in-finance, digital-assets, blockchain, consensus]
---
## Definition
**Proof of stake (PoS)** is a consensus rule in which the right to propose and confirm blocks is assigned at random with probability proportional to the coins a participant has locked as a deposit (*stake*). These participants are called **validators**. Ethereum has used it since September 2022.

## Properties
### Incentives
- Validators earn rewards for proposing and confirming blocks correctly.
- Provable misconduct, such as signing two different blocks for the same position, is punished by destroying part of the stake (**slashing**).

In [[Proof of Work]] the cost of security is energy. Here it is capital at risk.

### Comparison
| | Proof of work | Proof of stake |
|---|---|---|
| Scarce resource | computing power | coins locked |
| Energy use | very high | very low |
| Attack requires | majority of computing power | a large share of the stake (one third can stop finality, two thirds controls it in Ethereum) |
| After an attack | hardware is still usable | stake can be destroyed |
| Main worry | energy, mining pools | concentration of stake |

> [!note] Is it less secure?
> The slides call PoS less secure because a majority is cheaper to obtain. This is debated. The attacker's stake can be slashed, and buying a large share of the coins raises their price. The honest statement is that the two rest on different assumptions.

### "Nothing at stake"
Without penalties a validator could confirm every competing version of the chain at no cost, since no energy is spent. Slashing removes this incentive.

### Speed
Block time is a design choice and does not follow from PoS alone. In Ethereum there is one slot every 12 seconds (the slides give a rounder figure of 15). A block becomes *final*, reversible only if a third of the stake is destroyed, after about 13 minutes.

### Delegated proof of stake
<!-- ADDED: from MA2005B Cryptography and Security Applications -->
In **DPoS** the holders do not validate. They *vote*, with weight proportional to their coins, for a small number of delegates who take turns (EOS had 21). Agreement among few is quick. The price is concentration: with 21 delegates, 8 that act together exceed a third and can stop it ([[Byzantine Fault Tolerance]]).

### Proof of history
<!-- ADDED: from MA2005B Cryptography and Security Applications -->
Solana adds to proof of stake a clock, the **proof of history (PoH)**: a chain $h_{i+1}=H(h_i)$ that can only be calculated step by step. If an event is inserted in step $i$, it is shown that it existed before step $i+1$. Verifying is faster than generating, because the chain is cut in pieces that are checked in parallel.

It is *not* a consensus rule. It orders events and saves messages. The votes, weighted by stake, are still what decides.

## Examples
A validator with 32 coins out of 32 million staked is chosen to propose a block with probability $10^{-6}$ per slot. With 7,200 slots per day, the expected number of proposals is $0.0072$ per day, about 2.6 per year.

## See also
[[Proof of Work]], [[Blockchain]], [[Smart Contract]], [[Decentralized Finance]], [[Byzantine Fault Tolerance]]
