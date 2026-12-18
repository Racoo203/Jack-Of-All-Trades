---
title: "Probability Space"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 1 - Teoría de probabilidad"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 1.1 Teoría de conjuntos y probabilidad, 1.6 Generalización de la v.a. discreta; Walpole, Probabilidad y Estadística para Ingeniería y Ciencias, ch. 2"
tags: [statistical-modeling, probability, foundations]
---
## Definition
A **random (stochastic) experiment** can be repeated under identical conditions, all its possible outcomes are known in advance, and the outcome of any one run cannot be predicted with certainty. Its mathematical model is a **probability space** $(\Omega,\mathcal F,P)$:

- the **sample space** $\Omega$, the set of all possible outcomes;
- a collection $\mathcal F$ of subsets of $\Omega$ called **events**, closed under complements and countable unions (a $\sigma$-algebra; see [[Measurable Space]]); for a finite or countable $\Omega$ every subset can be an event;
- a **probability measure** $P:\mathcal F\to[0,1]$ satisfying **Kolmogorov's axioms**:
  1. $P(A)\ge0$ for every event $A$;
  2. $P(\Omega)=1$;
  3. if $A_1,A_2,\dots$ are pairwise **mutually exclusive** ($A_i\cap A_j=\varnothing$), then $P\big(\bigcup_i A_i\big)=\sum_i P(A_i)$.

## Properties
### Consequences of the axioms
- **Complement**: $P(A')=1-P(A)$, since $A$ and $A'$ are disjoint with union $\Omega$. In particular $P(\varnothing)=0$.
- **Monotonicity**: $A\subseteq B\Rightarrow P(A)\le P(B)$, because $B=A\cup(B\cap A')$ disjointly. Hence $0\le P(A)\le1$.
- **Addition rule**: $P(A\cup B)=P(A)+P(B)-P(A\cap B)$. *Proof.* $A\cup B=A\cup(B\cap A')$ and $B=(A\cap B)\cup(B\cap A')$, both disjoint; subtract. For mutually exclusive events it reduces to $P(A)+P(B)$.
- **Inclusion–exclusion** for three events:

$$
P(A\cup B\cup C)=P(A)+P(B)+P(C)-P(A\cap B)-P(A\cap C)-P(B\cap C)+P(A\cap B\cap C).
$$

### Three ways to assign probabilities
- **Classical**: with $N$ equally likely outcomes, $P(A)=\lvert A\rvert/N$. Theoretical; needs no experiment, but needs [[Counting Techniques]] and the symmetry assumption.
- **Frequentist**: $P(A)$ is the long-run relative frequency $f_A/n$. Justified by the **law of large numbers**: for every $\varepsilon>0$, $P\big(\lvert f_A/n-P(A)\rvert>\varepsilon\big)\to0$ as $n\to\infty$ (a coin-toss simulation in R shows the relative frequency of heads settling at 0.5). Empirical; often estimated by simulation.
- **Subjective**: a degree of belief, e.g. from experts, when repetition is impractical. The basis of [[Prior distribution|Bayesian priors]].

All three must satisfy the same axioms.

### Random variables live on it
A [[Random Variable]] is a function $X:\Omega\to\mathbb R$; events about $X$ such as $\{X\le x\}$ are events in $\mathcal F$, which is how $P$ is transported to the [[Probability Mass Function (PMF)]], [[Probability Density Function (PDF)]] and [[Cumulative Distribution Function (CDF)]].

## Examples
Roll two fair dice: $\Omega=\{(i,j):1\le i,j\le6\}$, 36 equally likely outcomes. $A=\{\text{sum}=7\}$ has 6 outcomes, $P(A)=1/6$; $B=\{\text{first die}=6\}$, $P(B)=1/6$; $A\cap B=\{(6,1)\}$, so $P(A\cup B)=6/36+6/36-1/36=11/36$.

## See also
[[Conditional Probability]], [[Stochastic Independence]], [[Law of Total Probability]], [[Counting Techniques]], [[Random Variable]], [[Measurable Space]]
