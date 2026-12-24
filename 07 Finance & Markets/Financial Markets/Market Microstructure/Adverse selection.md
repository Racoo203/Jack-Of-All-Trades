---
title: "Adverse selection"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 10 - Lending"
unit: "Market Microstructure"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 8 slides and revision deck (Lecture 10); Akerlof (1970); Stiglitz and Weiss (1981); Glosten and Milgrom (1985)"
tags: [big-data-in-finance, market-microstructure, asymmetric-information, liquidity]
---
## Definition
**Adverse selection** is a problem of hidden information *before* a contract or trade. One side knows more about quality or value, so the people who accept a given price are disproportionately those for whom the price is too good. The uninformed side must price this in, which drives good counterparties away. In BE367 it appears twice: in trading, and in lending.

## Properties
### The lemons problem (Akerlof)
Let quality be $q\sim U[0,1]$, known to the seller only. A seller accepts any price $p\ge q$, and a buyer values the good at $\tfrac32q$. At price $p\le1$ the goods offered have average quality $p/2$, worth $\tfrac34p<p$ to the buyer. No positive price works and the market disappears, although every trade would create value.

### In trading: the spread without any costs (Glosten and Milgrom)
<!-- ADDED: canonical, not in source notes -->
The value is $V=H$ or $L$ with probability $\tfrac12$ each. A fraction $\mu$ of traders is informed and trades in the right direction, and the others buy or sell with probability $\tfrac12$. By [[Bayes' theorem]],
$$P(\text{buy}\mid H)=\mu+\frac{1-\mu}{2}=\frac{1+\mu}2,\qquad P(H\mid\text{buy})=\frac{1+\mu}{2}.$$
A competitive [[Market makers|market maker]] quotes the conditional expectations
$$a=E[V\mid\text{buy}]=L+(H-L)\frac{1+\mu}2,\qquad b=E[V\mid\text{sell}]=L+(H-L)\frac{1-\mu}2,$$
so that $a-b=\mu(H-L)$. The spread is positive with zero operating cost and zero profit. It grows with the share of [[Informed traders]] and with the uncertainty about the value.

### In lending: raising the rate can lower the return (Stiglitz and Weiss)
A borrower with limited liability gains from upside and does not bear the full loss. Risky borrowers therefore accept higher rates than safe ones. When the lender raises the rate, the safe borrowers leave first, and the average quality of the pool falls. The lender may prefer to ration credit at a lower rate rather than to charge more. Remedies are screening, [[Fintech Lending|data-driven credit scoring]], collateral and signalling. The problem *after* the loan is [[Moral Hazard]].

## Examples
**Lending.** Each borrower needs 1. Half are safe (the project pays 1.15 for certain) and half are risky (it pays 1.30 with probability 0.75, otherwise 0). Safe borrowers accept rates up to 15%, risky ones up to 30%.

| Rate | Who borrows | Expected repayment per unit lent |
|---|---|---|
| 15% | both | $\frac12(1.15)+\frac12(0.75)(1.15)=1.006$ |
| 16% | risky only | $0.75(1.16)=0.870$ |
| 30% | risky only | $0.75(1.30)=0.975$ |

The best rate for the lender is 15%. Above it the return drops and never recovers.

**Trading.** With $H-L=\$1$ and 20% informed traders, the spread is \$0.20.

## See also
[[Moral Hazard]], [[Informed traders]], [[Market makers]], [[Spread, Ask & bid price]], [[Fintech Lending]], [[Credit Risk]]
