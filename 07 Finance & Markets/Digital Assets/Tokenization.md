---
title: "Tokenization"
domain: "Finance & Markets"
course: "Digital Assets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 9 - Blockchain and the Future of Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 9 slides"
tags: [big-data-in-finance, digital-assets, tokenization, blockchain]
---
## Definition
**Tokenization** of assets is the representation of ownership rights in a real-world asset (shares, bonds, property, commodities) by digital tokens on a [[Blockchain]]. It is unrelated to tokenisation of text in language processing ([[Textual Sentiment Analysis]]).

## Properties
### Steps for a share
1. **Custody**: a regulated institution holds the real shares and checks compliance with securities law.
2. **Issuance**: a [[Smart Contract]] creates tokens, each backed one to one by a share in custody.
3. **Trading** of tokens between wallets.
4. **Redemption**: the tokens are destroyed and the shares delivered.

### Expected benefits
- *Fractional ownership* of expensive assets.
- Trading at any hour and fast settlement. If the token and the money are on the same chain, both sides of the trade can be exchanged at once (*delivery versus payment*).
- Tokens can be used inside other contracts, for example as collateral in [[Decentralized Finance]].

### What does not change
The token is worth something only if the law recognises it as a claim on the asset. The holder depends on the custodian, so an intermediary is still needed. A token also does not make an asset liquid by itself: a building divided into a million tokens still needs buyers ([[Market Liquidity]]).

### Barriers
- **Scale**: throughput and cost of public blockchains.
- **Regulation**: rules differ among countries, and holders must be identified, while wallets are pseudonymous.

## Examples
A custodian holds 1,000 shares worth \$250 each and issues 100,000 tokens, each representing $0.01$ share, with fair value \$2.50. If the token trades at \$2.40, one can buy 100 tokens for \$240, redeem one share and sell it for \$250. This arbitrage keeps the prices close only if redemption is open, cheap and fast.

## See also
[[Blockchain]], [[Smart Contract]], [[Stablecoin]], [[Decentralized Finance]], [[Market Liquidity]]
