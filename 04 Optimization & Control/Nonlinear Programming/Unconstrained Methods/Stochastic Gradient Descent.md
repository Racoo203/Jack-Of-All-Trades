---
title: "Stochastic Gradient Descent"
domain: "Optimization & Control"
course: "Nonlinear Programming"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 3 - Entrenamiento de redes neuronales"
unit: "Unconstrained Methods"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 03 Aprendizaje de redes neuronales (gradiente descendente por lotes, estocástico, por mini-lotes; decaimiento de la tasa; momentum); notebook VGG_CNN_Act01 (batch size); Bottou, Curtis and Nocedal, SIAM Review 60 (2018)"
tags: [neural-networks-deep-learning, numerical-methods, training]
---
## Definition
Let the training loss be an average over $M$ examples, $J(\theta)=\frac1M\sum_{i=1}^{M}\ell_i(\theta)$. [[Steepest Descent|Gradient descent]] updates $\theta\leftarrow\theta-\eta\nabla J(\theta)$ with **learning rate** (step size) $\eta$. It comes in three variants that differ in how many examples each update uses:
- **Batch gradient descent:** $\theta\leftarrow\theta-\eta\,\frac1M\sum_{i=1}^{M}\nabla\ell_i(\theta)$. Every update processes the whole training set.
- **Stochastic gradient descent (SGD):** $\theta\leftarrow\theta-\eta\,\nabla\ell_i(\theta)$ for one example $i$ at a time. Either shuffle the data once per epoch and sweep it, or draw $i$ at random each step.
- **Mini-batch gradient descent:** $\theta\leftarrow\theta-\eta\,\frac1{b}\sum_{i\in B}\nabla\ell_i(\theta)$ for a random batch $B$ of size $b$. Common sizes are powers of 2 (8, 16, 32, 64, 128, …) to fit GPU memory and vectorised linear algebra. In deep learning, "SGD" usually means this variant.

An **epoch** is one full pass through the $M$ training examples. Batch GD makes 1 update per epoch, SGD makes $M$, and mini-batch makes $\lceil M/b\rceil$.

## Properties
### Unbiased but noisy gradient
If $B$ is drawn uniformly, $\mathbb E\big[\frac1b\sum_{i\in B}\nabla\ell_i\big]=\nabla J$, so each step follows the true gradient on average. Its variance falls like $1/b$. SGD is therefore a [[Stochastic Approximation]] (Robbins-Monro) method. The noise makes the path erratic, but each update is $M/b$ times cheaper, so SGD and mini-batch reach the neighbourhood of a minimum far faster in wall-clock time. The noise can also help escape shallow local minima and saddle points.

### Convergence needs a decaying step
With a constant $\eta$, SGD does not converge to the minimiser: it keeps fluctuating in a region whose size is proportional to $\eta$ times the gradient variance. Under convexity and bounded variance, the Robbins-Monro conditions $\sum_t\eta_t=\infty$ and $\sum_t\eta_t^2<\infty$ (for example $\eta_t=\eta_0/(1+kt)$) give convergence. For $\mu$-strongly convex $J$ with $\eta_t\propto1/t$, $\mathbb E[J(\theta_t)]-J^*=O(1/t)$.

### Learning-rate decay (course schedules)
The step should be large far from the minimum and small near it. With initial rate $\eta_0$, decay rate $k$ and epoch number $e$:
- time-based: $\eta=\dfrac{\eta_0}{1+k\,e}$;
- exponential: $\eta=\eta_0e^{-k e}$ (or $\eta_0\,0.95^{e}$);
- inverse square root: $\eta=\dfrac{\eta_0}{\sqrt{e}}$;
- step decay: halve $\eta$ every few epochs.

### Momentum
Momentum accelerates descent when successive gradients agree and damps it when they flip sign:
$$
\mathbf v_{t+1}=\gamma\,\mathbf v_t+\eta\,\nabla J(\theta_t),\qquad \theta_{t+1}=\theta_t-\mathbf v_{t+1},\qquad \gamma\in[0,1).
$$
$\gamma=0$ is plain SGD, and the usual choice is $\gamma=0.9$. Some start at $0.5$ and raise it to $0.9$ once learning stabilises. Unrolling gives $\mathbf v_{t+1}=\eta\sum_{s\le t}\gamma^{t-s}\nabla J(\theta_s)$, an exponentially weighted sum of past gradients. In a direction where the gradient is constant, the effective step is $\eta/(1-\gamma)$, which is 10× for $\gamma=0.9$. [[Nesterov Momentum]] evaluates the gradient at the look-ahead point $\theta_t-\gamma\mathbf v_t$.

### Batch size trade-offs (VGG activity 1)
- Small batches give noisier gradients, more updates per epoch and often better generalisation, but use the hardware poorly.
- Large batches give smoother gradients and higher throughput, but need more memory and may generalise worse unless $\eta$ is scaled up with $b$.

## Examples
Least squares with one parameter: $\ell_i(\theta)=\tfrac12(\theta-x_i)^2$ on data $x=(1,2,6)$, whose minimiser is $\bar x=3$, with $\eta=0.5$ and $\theta_0=0$:
- **Batch:** $\nabla J=\theta-\bar x$, so $\theta_1=0-0.5(0-3)=1.5$, then $\theta_2=2.25$, approaching 3 geometrically.
- **SGD**, sweeping in order 1, 2, 6: $\theta=0\to0.5\to1.25\to3.625$. That is one epoch, three noisy updates, and the iterate hovers around 3 rather than settling. A decaying $\eta_t$ makes it converge.

## See also
[[Steepest Descent]], [[Nesterov Momentum]], [[Adam Optimizer]], [[Stochastic Approximation]], [[Backpropagation]], [[Line Search]], [[Gradient]]
