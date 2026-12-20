---
title: "Approximate Inference in Bayesian Networks"
domain: "Machine Learning & AI"
course: "Probabilistic Reasoning"
unit: "Bayesian Networks"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 13 (approximate inference)"
tags: [reasoning-uncertainty, bayesian-networks, sampling]
---
## Definition
When exact inference ([[Variable Elimination]]) is too expensive, a query $P(X\mid e)$ in a [[Bayesian Network]] can be estimated from random samples. Four standard schemes, all [[Monte Carlo Method|Monte Carlo methods]]:

1. **Prior (direct) sampling.** Sample each variable in topological order from its CPT given the already-sampled parents. Each sample is a full assignment drawn from the joint $P(x_1,\dots,x_n)$.
2. **Rejection sampling.** Draw prior samples and discard those inconsistent with $e$; estimate $\hat P(x\mid e)=N(x,e)/N(e)$.
3. **Likelihood weighting.** Fix the evidence variables at $e$; sample only the others in topological order; give each sample the weight
$$
w=\prod_{E_j\in E}P(e_j\mid\text{parents}(E_j)),
$$
and estimate $\hat P(x\mid e)=\sum_{\text{samples with }X=x}w\big/\sum_{\text{all}}w$.
4. **Gibbs sampling (MCMC).** Start from any assignment consistent with $e$. Repeatedly pick a non-evidence variable $X_i$ and resample it from $P(X_i\mid\text{mb}(X_i))$, its distribution given its Markov blanket. Estimate the query by the fraction of time each value of $X$ is visited.

## Properties
### Consistency
- Prior sampling: by the [[Law of Large Numbers]], the frequency of any event converges to its probability, with standard error $O(1/\sqrt N)$.
- Rejection sampling: consistent, but it only keeps a fraction $P(e)$ of the samples. $P(e)$ shrinks exponentially with the number of evidence variables, so it is hopeless for much evidence.
- Likelihood weighting: consistent. The sampling distribution is $S(z,e)=\prod_{Z_i}P(z_i\mid\text{parents}(Z_i))$ over the non-evidence variables $Z$, and the weight is the missing factor, so $S(z,e)\,w(z,e)=P(z,e)$. Weighted counts are therefore proportional to the true joint. It degrades when evidence sits downstream of most variables, because a few samples carry almost all the weight.
- Gibbs sampling: the resampling steps define a Markov chain whose [[Stationary Distribution]] is $P(Z\mid e)$ (detailed balance holds for each step), so time averages converge if the chain is ergodic (always so when all CPT entries are strictly positive). Successive samples are correlated, and early "burn-in" samples are discarded.

### Markov blanket conditional
$$
P(x_i\mid\text{mb}(X_i))=\alpha\,P(x_i\mid\text{parents}(X_i))\prod_{Y_j\in\text{Children}(X_i)}P(y_j\mid\text{parents}(Y_j)),
$$
which only involves CPTs touching $X_i$, so each Gibbs step is cheap.

## Examples
Burglary network ([[Bayesian Network]]), query $P(B\mid j,m)\approx\langle0.284,0.716\rangle$. Since $P(j,m)\approx0.0021$, rejection sampling keeps about 2 samples per 1,000. Likelihood weighting keeps every sample, but a sample with $\neg a$ gets weight $0.05\times0.01=0.0005$, against $0.63$ with $a$, so the estimate rests on the few samples in which the alarm went off.

## See also
[[Bayesian Network]], [[Variable Elimination]], [[Monte Carlo Method]], [[Stationary Distribution]], [[Law of Large Numbers]]
