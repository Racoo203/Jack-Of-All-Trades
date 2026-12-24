---
title: "Moral Hazard"
domain: "Finance & Markets"
course: "Credit Risk"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 10 - Lending"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 revision deck (Lecture 10); Holmstrom and Tirole (1997)"
tags: [big-data-in-finance, credit-risk, asymmetric-information, lending]
---
## Definition
**Moral hazard** is a problem of hidden *action after* a contract is signed: one party can change their behaviour in a way that the other cannot observe or control, and does not bear the full consequences. In lending, the borrower may take more risk or make less effort once they have the money. The problem *before* the contract is [[Adverse selection]].

## Properties
### Risk shifting under limited liability
A borrower who repays $1+r$ only if the project succeeds keeps $\max(X-(1+r),0)$, where $X$ is the value of the project. This is the payoff of a [[Call option]] on the project, whose value rises with risk. The lender receives $\min(X,1+r)$ and loses from the same risk.

### The effect of the interest rate
Let the safe project pay $X_s$ for certain and the risky one $X_r>X_s$ with probability $p$, with $pX_r<X_s$. The borrower prefers the safe one if
$$X_s-(1+r)\ge p\,(X_r-(1+r))\quad\Longleftrightarrow\quad 1+r\le\frac{X_s-pX_r}{1-p}.$$
Above this rate the borrower switches to the risky project. A higher rate can thus reduce what the lender expects to receive, as with adverse selection.

### Remedies
- **Collateral or own funds**: the borrower loses something if the project fails.
- **Covenants**: conditions on the use of funds or on further debt.
- **Monitoring**: the traditional role of banks. If the lender sells the loan, their incentive to monitor falls.
- **Repeated relationships**: future access to credit is worth protecting.
- **Short maturities and staged payments.**

## Examples
A loan of 1 finances a safe project that pays 1.15 or a risky one that pays 1.20 with probability 0.7. The limit is $1+r\le(1.15-0.84)/0.3=1.0333$. At $r=10\%$ the borrower compares $0.05$ with $0.7(0.10)=0.07$ and chooses the risky project, although it is worth less in total ($0.84<1.15$).

With collateral $K$, lost on failure, the risky choice is worth $0.07-0.3K$. The safe project is chosen if $K\ge0.0667$, only 6.7% of the loan.

## See also
[[Adverse selection]], [[Fintech Lending]], [[Credit Risk]], [[Merton Model (Credit Risk)]], [[Call option]]
