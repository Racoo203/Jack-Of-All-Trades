---
title: "Stochastic Independence"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 1 - Teoría de probabilidad"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 1.2 Probabilidad condicional e independencia"
tags: [statistical-modeling, probability, foundations]
---
## Definition
Two events $A,B$ are **independent** if

$$
P(A\cap B)=P(A)\,P(B).
$$

When $P(B)>0$ this is equivalent to $P(A\mid B)=P(A)$: knowing that $B$ happened does not change the probability of $A$ ([[Conditional Probability]]). Events $A_1,\dots,A_n$ are **mutually independent** if $P\big(\bigcap_{i\in S}A_i\big)=\prod_{i\in S}P(A_i)$ for **every** subset $S$ of indices.

[[Random Variable|Random variables]] $X,Y$ are independent if $P(X\in A,\,Y\in B)=P(X\in A)P(Y\in B)$ for all sets $A,B$; equivalently the joint CDF, PMF or density factorises, $f_{X,Y}(x,y)=f_X(x)f_Y(y)$ (see [[Joint distribution]]).

## Properties
### Complements inherit independence
If $A,B$ are independent, so are $A,B'$ (and $A',B$, and $A',B'$). *Proof.* $P(A\cap B')=P(A)-P(A\cap B)=P(A)-P(A)P(B)=P(A)P(B')$. $\square$ Hence $P(A\mid B)=P(A\mid B')=P(A)$: neither $B$ nor its absence informs about $A$.

### Independent is not mutually exclusive
If $A,B$ are mutually exclusive with $P(A),P(B)>0$, then $P(A\cap B)=0\ne P(A)P(B)$: they are **dependent** (if one happens the other cannot). Exclusivity is about sets; independence is about probabilities.

### Pairwise does not imply mutual
Toss two fair coins; $A$ = first is heads, $B$ = second is heads, $C$ = both show the same face. Each pair is independent ($P=1/4=\frac12\cdot\frac12$), but $P(A\cap B\cap C)=1/4\ne1/8$.

### Consequences for random variables
For independent $X,Y$: $E[XY]=E[X]E[Y]$, so $\operatorname{Cov}(X,Y)=0$ and $\operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)$ (see [[Expected Value]], [[Pearson Correlation Coefficient]]). The converse fails: zero covariance does not imply independence. The sum's distribution is the [[Convolution]] of the marginals.

### Where the assumption enters statistics
"Random sample" means [[Independent and Identically Distributed (i.i.d)|i.i.d.]] observations; independent trials define the [[Binomial distribution]]; the [[Chi-Square Test of Independence]] tests it for two categorical variables.

## Examples
Coin tosses: $P(\text{heads on toss 2}\mid\text{heads on toss 1})=1/2=P(\text{heads on toss 2})$, so tosses are independent. In the smokers table of [[Conditional Probability]], $P(\text{woman}\cap\text{smoker})=0.190\ne P(\text{woman})P(\text{smoker})=0.476\times0.333=0.159$, so sex and smoking are dependent there.

## See also
[[Conditional Probability]], [[Probability Space]], [[Joint distribution]], [[Independent and Identically Distributed (i.i.d)]], [[Chi-Square Test of Independence]], [[Conditional Independence]]
