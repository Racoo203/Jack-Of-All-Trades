---
title: "Universal Approximation Theorem"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 2 - Redes neuronales"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 02 Redes neuronales (Teorema de la Aproximación Universal, 1989); Cybenko, Math. Control Signals Systems 2 (1989); Hornik, Neural Networks 4 (1991); Leshno, Lin, Pinkus and Schocken, Neural Networks 6 (1993)"
tags: [neural-networks-deep-learning, deep-learning, approximation-theory]
---
## Definition
**Theorem (one hidden layer).** Let $K\subset\mathbb R^n$ be compact and let $f:K\to\mathbb R$ be continuous. Let $\varphi:\mathbb R\to\mathbb R$ be continuous and **not a polynomial**. Then for every $\varepsilon>0$ there exist $N\in\mathbb N$, weights $\mathbf w_j\in\mathbb R^n$, biases $b_j$ and output weights $\alpha_j$ such that
$$
g(\mathbf x)=\sum_{j=1}^{N}\alpha_j\,\varphi(\mathbf w_j^\top\mathbf x+b_j)
\quad\text{satisfies}\quad \sup_{\mathbf x\in K}\lvert f(\mathbf x)-g(\mathbf x)\rvert<\varepsilon .
$$
Equivalently, one-hidden-layer networks are dense in $C(K)$ with the sup norm. For vector-valued $f$, apply the theorem to each output coordinate.

- Cybenko (1989) proved it for continuous **sigmoidal** $\varphi$, meaning $\varphi(u)\to1$ as $u\to\infty$ and $\to0$ as $u\to-\infty$.
- Hornik (1991) showed that the architecture, not the specific activation, is what matters.
- Leshno et al. (1993) proved that "non-polynomial" is exactly the right condition: it covers ReLU, tanh and Gaussian units.

<!-- CORRECTED: the course slide paraphrases the theorem as "one hidden layer with enough neurons is sufficient to solve almost any real-life learning problem"; changed because the theorem is only about approximating a continuous function on a compact set, and says nothing about learnability, the number of units needed or generalisation -->

## Properties
### What the theorem does not say
- **Existence only.** It does not say how to find the weights. [[Stochastic Gradient Descent|Gradient descent]] on a non-convex loss may not reach them.
- **No size bound.** $N$ can be astronomically large. Barron (1993) gives $O(1/\sqrt N)$ error rates only for functions with a bounded Fourier moment, and for general continuous $f$ the width needed can grow exponentially with $n$.
- **No generalisation guarantee.** Approximating the target on $K$ is different from learning it from finitely many noisy samples (see [[Bias-Variance Tradeoff]]).
- **Compactness matters.** On all of $\mathbb R^n$, uniform approximation can fail. For example, a bounded sigmoid network cannot track $f(x)=x$ as $x\to\infty$.

### Why polynomials are excluded
If $\varphi$ is a polynomial of degree $d$, then every $\varphi(\mathbf w^\top\mathbf x+b)$ is a polynomial of degree $\le d$ in $\mathbf x$, and so is any finite sum of them. Polynomials of bounded degree form a finite-dimensional, closed subspace of $C(K)$, which cannot be dense. In particular, linear activations give only linear functions (see [[Activation functions]]).

### Constructive intuition in one dimension
A steep sigmoid $\sigma(c(x-a))$ approximates a step at $a$. The difference of two steps, $\sigma(c(x-a))-\sigma(c(x-b))$, approximates the indicator of $[a,b]$. A continuous $f$ on $[0,1]$ is uniformly close to a staircase $\sum_j f(x_j)\,\mathbf 1_{[x_j,x_{j+1})}$, and each stair costs two hidden units. Shrinking the stairs and steepening the sigmoids drives the error below any $\varepsilon$. This is the idea behind the course's "combining regions" picture of the MLP.

### Depth
Width alone suffices in principle, but some functions that a deep network represents with polynomially many units need exponentially many units in a shallow one (depth-separation results, for example Telgarsky 2016). This is a theoretical reason to prefer deep architectures.

## Examples
Approximate $f(x)=x^2$ on $[0,1]$ with ReLU units. The piecewise-linear interpolant at the knots $0,\tfrac1N,\dots,1$ can be written $g(x)=\sum_j\alpha_j\,\mathrm{ReLU}(x-x_j)$, with $\alpha_j$ equal to the change in slope at knot $x_j$. Its error is at most $\max\lvert f''\rvert h^2/8=\tfrac1{4N^2}$, so $N=10$ hidden units give error $\le0.0025$.

## See also
[[Fully-connected Neural Networks]], [[Neural Networks]], [[Activation functions]], [[Bias-Variance Tradeoff]]
