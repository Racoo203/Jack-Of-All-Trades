---
title: "Stablecoin"
domain: "Finance & Markets"
course: "Digital Assets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 9 - Blockchain and the Future of Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 9 slides; Diamond and Dybvig (1983), Bank runs, deposit insurance, and liquidity; GENIUS Act (United States, 2025)"
tags: [big-data-in-finance, digital-assets, cryptocurrency, money]
---
## Definition
A **stablecoin** is a token on a [[Blockchain]] whose value is intended to stay fixed against another asset, usually one US dollar. It aims to combine the programmability of tokens with the stable value that money needs as a medium of exchange and unit of account.

## Properties
### How the peg is supported
| Type | Backing | Main risk | Example |
|---|---|---|---|
| Fiat-backed | cash and short-term government debt held by an issuer | quality and access to the reserves; trust in the issuer | USDC, USDT |
| Crypto-backed | more than 100% in cryptocurrency, locked in a contract | sudden fall of the collateral | DAI |
| Algorithmic | rules that change supply, with little or no real backing | loss of confidence | TerraUSD, which collapsed in May 2022 |

### Arbitrage keeps the price near 1
If the issuer creates and redeems coins at \$1:
- price below 1: buy the coin, redeem it at \$1, and supply falls;
- price above 1: create coins at \$1, sell them, and supply rises.

The peg is only as strong as the ability to redeem.

### Run risk
A stablecoin works like a bank deposit without deposit insurance. If holders doubt the reserves, each has an incentive to redeem before the others, and forced sales of the reserves can confirm the fear.

### Regulation
The European Union regulates issuers under MiCA. In the United States the GENIUS Act of July 2025 requires payment stablecoins to be fully backed by liquid reserves.

## Examples
A coin trades at \$0.98 and the issuer redeems at \$1 for a fee of 0.1%. Buying 100,000 coins costs \$98,000, redemption yields \$99,900, and the profit is \$1,900. If redemption is suspended this arbitrage is impossible and the price can fall freely.

## See also
[[Bitcoin]], [[Central Bank Digital Currency]], [[Decentralized Finance]], [[Smart Contract]], [[No-arbitrage principle]]
