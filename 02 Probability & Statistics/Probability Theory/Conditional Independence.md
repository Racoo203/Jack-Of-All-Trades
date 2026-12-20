---
title: "Conditional Independence"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA2014"
course_name: "Reasoning and Uncertainty Methods"
course_unit: "Modulo 1 - Incertidumbre"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 12-13"
tags: [reasoning-uncertainty, probability, foundations]
---
## Definition
Random variables $X$ and $Y$ are **conditionally independent given $Z$**, written $X\perp Y\mid Z$, if for all values $x,y$ and every $z$ with $P(z)>0$
$$
P(x,y\mid z)=P(x\mid z)\,P(y\mid z).
$$
Once $Z$ is known, learning $Y$ tells you nothing more about $X$. Sets of variables are handled the same way. It is the conditional version of [[Stochastic Independence]], with [[Conditional Probability]] in place of plain probability.

## Properties
### Equivalent forms
For $P(y,z)>0$ the following are equivalent:
1. $P(x,y\mid z)=P(x\mid z)P(y\mid z)$;
2. $P(x\mid y,z)=P(x\mid z)$;
3. $P(y\mid x,z)=P(y\mid z)$ (when $P(x,z)>0$).

*Proof (1 ⇒ 2).* $P(x\mid y,z)=\dfrac{P(x,y\mid z)}{P(y\mid z)}=\dfrac{P(x\mid z)P(y\mid z)}{P(y\mid z)}=P(x\mid z)$. *(2 ⇒ 1).* $P(x,y\mid z)=P(x\mid y,z)P(y\mid z)=P(x\mid z)P(y\mid z)$. Form 3 follows from 1 by symmetry. $\square$

A further equivalent form: $p(x,y,z)=g(x,z)\,h(y,z)$ for some non-negative functions $g,h$ (factorisation criterion).

### Neither notion implies the other
- **Independent but not conditionally independent.** Let $X,Y$ be independent fair coins and $Z=X\oplus Y$ (exclusive or). Then $X\perp Y$, but given $Z=0$ we know $X=Y$, so $P(X=1,Y=1\mid Z=0)=\tfrac12\ne P(X=1\mid Z=0)P(Y=1\mid Z=0)=\tfrac14$. Conditioning on a common effect creates dependence (explaining away; see [[D-separation]]).
- **Conditionally independent but not independent.** In the dentist domain of [[Joint distribution]], Toothache and Catch are independent given Cavity, yet marginally dependent: both are evidence of the same cause.

### Why it matters: parameter count
If effects $E_1,\dots,E_n$ are conditionally independent given a cause $C$,
$$
P(C,E_1,\dots,E_n)=P(C)\prod_{i=1}^n P(E_i\mid C).
$$
For Boolean variables this needs $1+2n$ numbers instead of $2^{n+1}-1$: linear instead of exponential. This "naive Bayes" structure is the [[Naive Bayes Classifier]], and the general version, one factor per variable given its parents, is the [[Bayesian Network]].

## Examples
In the dentist table, given cavity: $P(t,c\mid\text{cavity})=0.108/0.2=0.54$ and $P(t\mid\text{cavity})P(c\mid\text{cavity})=(0.12/0.2)(0.18/0.2)=0.6\times0.9=0.54$. Given ¬cavity: $0.016/0.8=0.02$ and $(0.08/0.8)(0.16/0.8)=0.1\times0.2=0.02$. Both match, so Toothache $\perp$ Catch $\mid$ Cavity.

## See also
[[Stochastic Independence]], [[Conditional Probability]], [[Joint distribution]], [[Bayesian Network]], [[D-separation]], [[Naive Bayes Classifier]], [[Markov Property]]
