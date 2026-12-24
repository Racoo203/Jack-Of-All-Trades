---
title: "Bitcoin"
domain: "Finance & Markets"
course: "Digital Assets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 9 - Blockchain and the Future of Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 9 slides; Nakamoto (2008); Makarov and Schoar (2022), Cryptocurrencies and decentralized finance"
tags: [big-data-in-finance, digital-assets, cryptocurrency, blockchain]
---
## Definition
**Bitcoin** is a digital currency and payment system that works without a central administrator. It was proposed in 2008 under the name Satoshi Nakamoto. Payments go directly from one person to another and are recorded on a public [[Blockchain]] secured by [[Proof of Work]]. The currency unit is written BTC.

## Properties
### How a payment is recorded
1. **Account**: the payer signs the transaction with their private key and sends it to the network.
2. **Processing**: miners group transactions into a block and compete to find a valid hash.
3. **Bookkeeping**: the other nodes check the block and add it to their copy of the ledger.

### Miners' income
- **Transaction fees**, chosen by the payers. Since space in a block is limited, miners take the highest fees first.
- **Block reward**, the only source of new coins. It started at 50 BTC and halves every 210,000 blocks, about every four years. It has been 3.125 BTC since April 2024.

### Limited supply
$$210{,}000\times50\times\sum_{i=0}^{\infty}2^{-i}=210{,}000\times100=21\text{ million BTC}.$$
Rounding to the smallest unit makes the actual limit slightly lower. As the reward disappears, security will have to be paid by fees.

### Capacity
One block arrives about every ten minutes with roughly 2,000 to 4,000 transactions, that is $3{,}000/600=5$ transactions per second.

> [!note] Block size
> The slides give a limit of 1 MB. Since 2017 the limit has been defined as 4 million *weight units*, which allows blocks larger than 1 MB (at most 4 MB in theory).

### As money
Its high volatility makes it a poor unit of account and an inconvenient means of payment, which is the motive for the [[Stablecoin]]. The course separates *transaction* coins (Bitcoin, Litecoin) from *platform* coins (Ether, Solana), which are used to run [[Smart Contract|smart contracts]].

## Examples
A block contains 3,000 transactions with an average fee of $0.00005$ BTC. The miner receives $3.125+0.15=3.275$ BTC, of which fees are 4.6%.

## See also
[[Blockchain]], [[Proof of Work]], [[Stablecoin]], [[Digital Signature Scheme]], [[Central Bank Digital Currency]], [[Merkle Tree]], [[Internet Anonymity]]
