---
title: "Conditional Probability"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 1 - Teoría de probabilidad"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 1.2 Probabilidad condicional e independencia; Activity 1.2"
tags: [statistical-modeling, probability, foundations]
---
## Definition
For events $A,B$ in a [[Probability Space]] with $P(B)>0$, the **conditional probability of $A$ given $B$** is

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)} .
$$

Knowing that $B$ occurred shrinks the sample space to $B$; $P(\cdot\mid B)$ re-normalises probabilities inside it.

## Properties
### It is a probability measure
For fixed $B$, $A\mapsto P(A\mid B)$ satisfies the axioms: it is $\ge0$, $P(B\mid B)=1$, and it is countably additive because $(\bigcup A_i)\cap B=\bigcup(A_i\cap B)$ stays disjoint. So all the usual rules apply inside it, e.g. $P(A'\mid B)=1-P(A\mid B)$.

### Multiplication rule
Rearranging the definition:

$$
P(A\cap B)=P(B)\,P(A\mid B)=P(A)\,P(B\mid A),
$$

and by induction (the chain rule)

$$
P(A_1\cap A_2\cap\cdots\cap A_n)=P(A_1)\,P(A_2\mid A_1)\,P(A_3\mid A_1\cap A_2)\cdots P(A_n\mid A_1\cap\cdots\cap A_{n-1}).
$$

This is what a **tree diagram** computes: multiply along a branch for "and", add across branches for "or".

### Independence as a special case
$A$ and $B$ are [[Stochastic Independence|independent]] iff $P(A\mid B)=P(A)$ (when $P(B)>0$), i.e. iff the multiplication rule reduces to $P(A\cap B)=P(A)P(B)$.

### Reversing the condition
$P(A\mid B)\ne P(B\mid A)$ in general. Converting one into the other needs [[Bayes' theorem]], whose denominator is the [[Law of Total Probability]].

## Examples
**Smokers.** 105 people:

| | Smoker | Non-smoker | Total |
|---|---|---|---|
| Women | 20 | 30 | 50 |
| Men | 15 | 40 | 55 |
| Total | 35 | 70 | 105 |

$P(\text{woman}\cup\text{smoker})=(50+35-20)/105=0.619$; $P(\text{woman}\cap\text{smoker})=20/105=0.190$; $P(\text{woman}\mid\text{smoker})=20/35=0.571$; $P(\text{smoker}\mid\text{woman})=20/50=0.4$. Since $P(\text{woman}\mid\text{smoker})=0.571\ne P(\text{woman})=0.476$, sex and smoking are not independent in this group.

**Urn, with and without replacement.** 3 blue, 4 red, 2 green balls; draw two. With replacement $P(\text{both blue})=(3/9)^2=0.111$; without replacement $P=\frac39\cdot\frac28=0.083$ (the second factor is conditional on the first draw).

## See also
[[Probability Space]], [[Stochastic Independence]], [[Law of Total Probability]], [[Bayes' theorem]], [[Joint distribution]]
