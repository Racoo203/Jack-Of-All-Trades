---
title: "Law of Total Probability"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 1 - Teoría de probabilidad"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 1.2 Probabilidad condicional e independencia (regla de Bayes); Activity 1.2"
tags: [statistical-modeling, probability, foundations]
---
## Definition
Let $B_1,\dots,B_k$ be a **partition** of the sample space: pairwise mutually exclusive, $\bigcup_i B_i=\Omega$, and $P(B_i)>0$. Then for any event $A$,

$$
P(A)=\sum_{i=1}^k P(A\mid B_i)\,P(B_i).
$$

The continuous analogue, for a random variable $Y$ with density $f_Y$, is $P(A)=\int P(A\mid Y=y)\,f_Y(y)\,dy$; for expectations, $E[X]=\sum_i E[X\mid B_i]P(B_i)$.

## Properties
### Proof
Since the $B_i$ partition $\Omega$, $A=\bigcup_i(A\cap B_i)$ with the pieces disjoint. By the third axiom and the multiplication rule ([[Conditional Probability#Multiplication rule]]), $P(A)=\sum_iP(A\cap B_i)=\sum_iP(A\mid B_i)P(B_i)$. $\square$

### Tree-diagram reading
First-level branches are the $B_i$ with probabilities $P(B_i)$; second-level branches carry $P(A\mid B_i)$. $P(A)$ is the sum over all paths ending in $A$ of the product along each path.

### Gateway to Bayes' rule
Combining with the definition of conditional probability gives [[Bayes' theorem]]:

$$
P(B_j\mid A)=\frac{P(A\mid B_j)P(B_j)}{\sum_{i}P(A\mid B_i)P(B_i)} ,
$$

which updates the **prior** probabilities $P(B_j)$ to **posterior** probabilities after observing $A$. The law of total probability supplies the denominator.

## Examples
<!-- ADDED: canonical, not in source notes -->
**Three suppliers.** A plant buys 50% of a part from supplier 1, 30% from 2 and 20% from 3, with defect rates 1%, 2% and 3%. Then $P(D)=0.5(0.01)+0.3(0.02)+0.2(0.03)=0.017$. Given a defective part, $P(\text{supplier }3\mid D)=0.2(0.03)/0.017=0.353$: supplier 3 provides 20% of the parts but 35% of the defects.

## See also
[[Conditional Probability]], [[Bayes' theorem]], [[Probability Space]], [[Expected Value]]
