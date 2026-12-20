---
title: Joint distribution
domain: Probability & Statistics
course: Probability Theory
course_code: "MA2014"
course_name: "Reasoning and Uncertainty Methods"
course_unit: "Modulo 1 - Incertidumbre"
level: MSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 12 (Quantifying Uncertainty)"
tags: [reasoning-uncertainty, probability, foundations]
---
## Definition
The **joint distribution** of random variables $X_1,\dots,X_n$ on one [[Probability Space]] gives the probability of every combination of their values at once.
- Discrete case: the joint [[Probability Mass Function (PMF)]] $p(x_1,\dots,x_n)=P(X_1=x_1,\dots,X_n=x_n)$, with $p\ge 0$ and $\sum_{x_1,\dots,x_n}p=1$.
- Continuous case: a joint [[Probability Density Function (PDF)]] $f(x_1,\dots,x_n)\ge 0$ with $P\big((X_1,\dots,X_n)\in A\big)=\int_A f\,dx$ and total integral 1.
- In general: the joint CDF $F(x_1,\dots,x_n)=P(X_1\le x_1,\dots,X_n\le x_n)$.

In AI the discrete table over all variables of a domain is called the **full joint distribution**. It is a complete model of the agent's uncertain beliefs: every probabilistic query can be answered from it.

## Properties
### Marginalisation
A subset of variables has the distribution obtained by summing (integrating) out the rest:
$$
P(Y)=\sum_{z}P(Y,z),\qquad f_Y(y)=\int f(y,z)\,dz .
$$
Writing $P(Y,z)=P(Y\mid z)P(z)$ gives **conditioning**, $P(Y)=\sum_z P(Y\mid z)P(z)$, which is the [[Law of Total Probability]].

### Inference by enumeration
Split the variables into the query $X$, the evidence $E=e$ and the hidden ones $Y$. By the definition of [[Conditional Probability]],
$$
P(X\mid e)=\frac{P(X,e)}{P(e)}=\alpha\,P(X,e)=\alpha\sum_{y}P(X,e,y),
$$
where $\alpha=1/P(e)$ is a **normalisation constant**. It does not need to be computed separately: compute $P(X,e)$ for every value of $X$ and rescale so the entries sum to 1.

### Why the full joint does not scale
With $n$ variables of $d$ values each, the table has $d^n$ entries ($d^n-1$ free parameters), and enumeration costs $O(d^n)$ time. Thirty Boolean symptoms already need about $10^9$ numbers. The fix is structure: [[Stochastic Independence]] and, far more often, [[Conditional Independence]] factorise the joint into small pieces. A [[Bayesian Network]] is exactly such a factorisation.

### Independence as factorisation
$X$ and $Y$ are independent if and only if the joint factorises, $p(x,y)=p_X(x)\,p_Y(y)$ for all $x,y$ (densities for continuous variables). See [[Stochastic Independence]].

## Examples
The AIMA dentist domain has three Boolean variables: Cavity, Toothache, Catch (the probe catches).

| | toothache, catch | toothache, ¬catch | ¬toothache, catch | ¬toothache, ¬catch |
|---|---|---|---|---|
| cavity | 0.108 | 0.012 | 0.072 | 0.008 |
| ¬cavity | 0.016 | 0.064 | 0.144 | 0.576 |

- Marginal: $P(\text{cavity})=0.108+0.012+0.072+0.008=0.2$.
- Evidence: $P(\text{toothache})=0.108+0.012+0.016+0.064=0.2$.
- Query by enumeration: $P(\text{Cavity}\mid\text{toothache})=\alpha\langle 0.108+0.012,\;0.016+0.064\rangle=\alpha\langle0.12,0.08\rangle=\langle0.6,0.4\rangle$.

Toothache and Catch are not independent ($P(t,c)=0.124\ne P(t)P(c)=0.2\times0.34=0.068$), but they are conditionally independent given Cavity; see [[Conditional Independence]].

## See also
[[Probability Mass Function (PMF)]], [[Probability Density Function (PDF)]], [[Conditional Probability]], [[Law of Total Probability]], [[Stochastic Independence]], [[Conditional Independence]], [[Bayesian Network]], [[Copula]]
