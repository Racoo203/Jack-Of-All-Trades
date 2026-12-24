---
title: "Differential Privacy"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Dwork and Roth, The Algorithmic Foundations of Differential Privacy (2014)"
tags: [data-governance, privacy, anonymization]
---
## Definition
Two databases are **neighbours**, $D\sim D'$, if they differ in the row of one person (one has it and the other does not). A random algorithm $\mathcal M$ is **$\varepsilon$-differentially private** if for all neighbours $D,D'$ and every set of results $S$
$$
P(\mathcal M(D)\in S)\le e^{\varepsilon}\,P(\mathcal M(D')\in S).
$$
In words: the published result would be almost equally probable *without your data*. A small $\varepsilon$ means more privacy and more noise.

It is a property of the algorithm, and it makes no assumption on what the attacker knows.

## Properties
### Laplace mechanism
The **sensitivity** of $f$ is $\Delta f=\max_{D\sim D'}\lvert f(D)-f(D')\rvert$. Publishing $\mathcal M(D)=f(D)+Z$, with $Z$ of density $\frac1{2b}e^{-\lvert z\rvert/b}$ and $b=\Delta f/\varepsilon$, is $\varepsilon$-differentially private.

*Proof.* The ratio of densities at any point $x$ is
$$
\frac{e^{-\lvert x-f(D)\rvert/b}}{e^{-\lvert x-f(D')\rvert/b}}
=e^{(\lvert x-f(D')\rvert-\lvert x-f(D)\rvert)/b}
\le e^{\lvert f(D)-f(D')\rvert/b}\le e^{\Delta f/b}=e^{\varepsilon},
$$
by the triangle inequality. Integrating over $S$ gives the definition. $\blacksquare$

The noise does not depend on the size of the database. In a count ($\Delta f=1$) with $\varepsilon=0.5$, $b=2$: standard deviation $b\sqrt2=2.83$, and with 95% probability the error is below $b\ln20\approx6$. That is nothing over 10,000 people, and everything over 5.

### It accumulates
If $\mathcal M_1$ is $\varepsilon_1$-private and $\mathcal M_2$ is $\varepsilon_2$-private, with independent noise, publishing both is $(\varepsilon_1+\varepsilon_2)$-private.
*Proof.* The joint density is the product, and each factor changes at most by $e^{\varepsilon_i}$. $\blacksquare$

So $\varepsilon$ is a **budget** that is spent with each question. If the same count could be asked without limit, the average would remove the noise.

### It resists later processing
If $\mathcal M$ is $\varepsilon$-private and $g$ does not look at the data, $g\circ\mathcal M$ is as well: $P(g(\mathcal M(D))\in S)=P(\mathcal M(D)\in g^{-1}(S))$, and the definition applies. Rounding, or putting negatives at zero, does not spend budget. No later table can undo the protection.

### Randomised response
To ask something delicate: each person tosses a coin. If it is heads they answer the truth. If it is tails they toss again and answer "yes" or "no" according to the second toss. Then $P(\text{yes}\mid\text{true yes})=\tfrac34$ and $P(\text{yes}\mid\text{true no})=\tfrac14$, a ratio of 3, so it is private with $\varepsilon=\ln3\approx1.10$. Nobody needs to trust whoever collects the data.

If $q$ is the proportion that answers yes, $q=\tfrac34p+\tfrac14(1-p)$ and the real proportion is estimated as $\hat p=2\hat q-\tfrac12$. The price is that its variance is 4 times that of $\hat q$.

### What it does not protect
Conclusions on the population. If a study shows that smoking causes cancer, a smoker is affected *whether or not* they took part. And with a large $\varepsilon$ the guarantee is empty: $e^{10}\approx22{,}000$.

## Examples
**Attack that it prevents.** The gym publishes "37 members have an injury". A member leaves and it publishes "36". The difference reveals that member. With Laplace noise of $b=2$ the two published numbers can come out in any order, and the difference proves nothing.

**Randomised response.** Of 1000 answers, 400 are yes: $\hat p=2(0.4)-0.5=0.30$. The standard error is $2\sqrt{0.4\cdot0.6/1000}=0.031$. With direct and honest answers it would be 0.014.

## See also
[[k-Anonymity]], [[Data Ethics and Privacy]], [[Data Protection Techniques]], [[Sensitive Data Classification]], [[KL-divergence]], [[Bernoulli distribution]], [[Federated Learning]]
