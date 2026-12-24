---
title: "Automated Market Maker"
domain: "Finance & Markets"
course: "Digital Assets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 9 - Blockchain and the Future of Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 9 slides; Adams, Zinsmeister and Robinson (2020), Uniswap v2 Core"
tags: [big-data-in-finance, digital-assets, defi, market-making]
---
## Definition
An **automated market maker (AMM)** is a [[Smart Contract]] that holds reserves of two assets and trades with anyone at a price given by a formula instead of an order book. In the **constant product** rule, used by early versions of Uniswap, the reserves $x$ and $y$ satisfy
$$x\,y=k$$
before and after each trade, apart from fees. Anyone may deposit both assets and earn a share of the fees (0.3% of each trade in the standard case).

## Properties
### Price
Moving along $xy=k$, $y\,dx+x\,dy=0$. The price of the first asset in units of the second for a very small trade is
$$P=-\frac{dy}{dx}=\frac yx.$$

### Trade of finite size
Selling $\Delta x$ with fee $\phi$ gives $(x+(1-\phi)\Delta x)(y-\Delta y)=xy$, hence
$$\Delta y=\frac{y\,(1-\phi)\Delta x}{x+(1-\phi)\Delta x}.$$
Without a fee the average price is $\dfrac{\Delta y}{\Delta x}=\dfrac{P}{1+\Delta x/x}$. The [[Market impact]] depends on the size relative to the pool, so deeper pools give better prices. The pool can never be emptied, because the price moves without limit.

### Who corrects the price
The pool does not know the outside price. When they differ, arbitrageurs trade until $y/x$ equals it. They are the *informed traders* of this market ([[Informed traders]]), and the depositors pay for the correction.

### Impermanent loss
Deposit $x_0,y_0$ at price $P_0$, and let the price change to $\rho P_0$. From $xy=k$ and $y/x=\rho P_0$ the reserves become $x_0/\sqrt\rho$ and $y_0\sqrt\rho$. The position is worth $2y_0\sqrt\rho$ (without fees), against $y_0(1+\rho)$ for holding the two assets, so
$$\text{relative loss}=\frac{2\sqrt\rho}{1+\rho}-1\le0,$$
by the inequality of the arithmetic and geometric means, with equality only for $\rho=1$. Fees must compensate for this loss, which is [[Adverse selection]] in another form.

## Examples
Pool of 100 ETH and 200,000 USDC: $P=2{,}000$. Selling 1 ETH with a 0.3% fee gives
$$\Delta y=\frac{200{,}000(0.997)}{100.997}=1{,}974.32\text{ USDC},$$
that is 1.28% below 2,000: about 0.3% is the fee and 1% the impact. Selling 10 ETH gives $18{,}132$, only $1{,}813$ each.

If the price doubles, a depositor has 5.7% less than by holding. If it becomes four times higher, 20% less.

## See also
[[Decentralized Finance]], [[Smart Contract]], [[Market makers]], [[Limit Order Books (LOBs)]], [[Market impact]], [[Adverse selection]]
