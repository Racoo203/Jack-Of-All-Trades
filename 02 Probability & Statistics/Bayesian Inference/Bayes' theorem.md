---
title: "Bayes' theorem"
domain: "Probability & Statistics"
course: "Bayesian Inference"
course_code: "MA318"
course_name: "Bayesian Statistics"
course_unit: "Chapter 3 - Bayesian Inference"
level: MSc
status: drafted
confidence: 0
source: mixed
tags: [bayesian-statistics, foundations]
---
## Definition
For disjoint events $A_1, \dots, A_m$ whose union has probability one, with prior probabilities $P(A_i)$ known and $P(B|A_i)$ known for each $A_i$, Bayes' theorem states
$$
P(A_i|B) = \frac{P(B|A_i)P(A_i)}{\sum_{j=1}^m P(B|A_j)P(A_j)}
$$
Replacing $A_i$ by a parameter value $\theta_i$ and $B$ by observed data $x$ gives the formula for the [[Posterior distribution]] in terms of the [[Likelihood function]] and the [[Prior distribution]]: $\theta$ is treated as a random variable with marginal (prior) probability $P(\theta)$, and Bayes' theorem gives the conditional (posterior) distribution of $\theta$ given $x$.

## Properties
### Law of Total Probability gives the normalizing constant
The denominator is just the Law of Total Probability applied to the partition $\{A_j\}$:
$$
P(B) = \sum_{j=1}^m P(B|A_j)P(A_j)
$$
This term does not depend on $A_i$ (or $\theta$), so it acts purely as a normalizing constant — this is why the [[Posterior distribution]] can often be written as $\pi(\theta|x) \propto f(x|\theta)\pi(\theta)$ without evaluating it explicitly.

### Continuous form
For a continuous parameter $\theta$ with prior density $\pi(\theta)$ and likelihood $f(x|\theta)$,
$$
\pi(\theta|x) = \frac{f(x|\theta)\pi(\theta)}{\int f(x|\theta)\pi(\theta)\,d\theta}
$$

### Causal and diagnostic directions
<!-- ADDED: canonical (AIMA 4e ch. 12), from the MA2014 batch -->
In reasoning under uncertainty the conditional usually known is **causal**, $P(\text{effect}\mid\text{cause})$: it describes how a disease produces a symptom and is stable across populations. What the agent needs is **diagnostic**, $P(\text{cause}\mid\text{effect})$, and Bayes' theorem converts one into the other. The diagnostic probability moves with the prior: if a disease becomes ten times more common, $P(\text{disease}\mid\text{symptom})$ changes while $P(\text{symptom}\mid\text{disease})$ does not, which is why models store the causal direction.

### Combining several pieces of evidence
With effects $e_1,\dots,e_n$ of a cause $C$,
$$
P(C\mid e_1,\dots,e_n)=\alpha\,P(e_1,\dots,e_n\mid C)\,P(C).
$$
The joint likelihood needs a table exponential in $n$, unless the effects are conditionally independent given the cause ([[Conditional Independence]]), in which case
$$
P(C\mid e_1,\dots,e_n)=\alpha\,P(C)\prod_{i=1}^{n}P(e_i\mid C),
$$
the model behind the [[Naive Bayes Classifier]] and the simplest [[Bayesian Network]]. Equivalently, in odds form each independent piece of evidence multiplies the prior odds by its likelihood ratio $P(e_i\mid c)/P(e_i\mid\neg c)$.

## Examples
**Diagnostic test.** A blood test for a disease has $P(X=1|\theta=1)=0.8$, $P(X=1|\theta=0)=0.3$, with prior $P(\theta=1)=0.05$. By total probability, $P(X=1) = 0.8(0.05) + 0.3(0.95) = 0.325$. Applying Bayes' theorem,
$$
P(\theta=1|X=1) = \frac{0.8 \times 0.05}{0.325} = 0.123
$$
Even with a positive test, the posterior probability of disease is only 12.3% — the low prior prevalence dominates the moderately informative test. This illustrates why the prior cannot be ignored in Bayesian inference.

## See also
[[Prior distribution]], [[Posterior distribution]], [[Likelihood function]], [[Conjugate prior]], [[Conditional Independence]], [[Naive Bayes Classifier]], [[Bayesian Network]]
