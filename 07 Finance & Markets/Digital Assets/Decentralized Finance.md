---
title: "Decentralized Finance"
domain: "Finance & Markets"
course: "Digital Assets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 9 - Blockchain and the Future of Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 9 slides; Makarov and Schoar (2022), Cryptocurrencies and decentralized finance; Maker protocol documentation (liquidations)"
tags: [big-data-in-finance, digital-assets, defi, lending]
---
## Definition
**Decentralized finance (DeFi)** provides financial services (exchange, lending, investment) through [[Smart Contract|smart contracts]] on a public [[Blockchain]], without a bank or broker in the middle. Its aims are lower cost, transparency and less need to trust an intermediary.

## Properties
### Three applications
1. **Decentralised exchanges**, mostly based on an [[Automated Market Maker]].
2. **Borrowing and lending** against collateral (Maker, Aave, Compound).
3. **Yield farming**: moving funds among protocols to earn the best return from staking, fees, interest and free tokens.

### Collateralised loans
The borrower is anonymous, so there is no credit check and no legal claim. The solution to [[Adverse selection]] and [[Moral Hazard]] is **over-collateralisation**. With collateral of $C$ coins at price $P$ and debt $D$, the collateral ratio is $CP/D$, and it must stay above a minimum $m>1$. The position is liquidated when
$$P<P^*=\frac{mD}{C}.$$

> [!warning] What happens at liquidation
> The slides say that the contract ends and "your ETH is returned". What happens is that the protocol sells collateral to repay the debt plus a penalty. The borrower keeps the loan they received, and gets back only the collateral that is *left over*, if any.

### Why borrow against more than you receive?
To obtain cash without selling the coin, or to build leverage: buying more of the coin with the loan and depositing it again. If each round lends $1/k$ of the collateral value, repeated rounds give a maximum exposure of
$$1+\frac1k+\frac1{k^2}+\dots=\frac{k}{k-1}$$
times the initial capital: 3 times for $k=1.5$.

### Risks
- **Code risk**: errors and attacks.
- **Oracle risk**: a manipulated price triggers false liquidations.
- **Liquidation spirals**: falling prices force sales, which lower prices further ([[Flash Crash]]).
- **Governance**: voting tokens are often held by a few, so decentralisation is partial.
- High advertised yields are often paid in a protocol's own new tokens.

## Examples
A borrower deposits 10 ETH at \$2,000 and borrows 10,000 DAI. The ratio is $2.0$. With $m=1.5$, $P^*=1.5(10{,}000)/10=\$1{,}500$, a fall of 25%.

At \$1,500 with an illustrative penalty of 13%, the protocol must recover 11,300 DAI and sells $11{,}300/1{,}500=7.53$ ETH. The borrower receives $2.47$ ETH and still has the 10,000 DAI, in total \$13,700. Without the loan they would hold 10 ETH worth \$15,000. The difference is the penalty.

## See also
[[Smart Contract]], [[Automated Market Maker]], [[Stablecoin]], [[Blockchain]], [[Fintech Lending]], [[Credit Risk]]
