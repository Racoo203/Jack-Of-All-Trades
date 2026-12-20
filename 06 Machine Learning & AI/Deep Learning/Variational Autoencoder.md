---
title: "Variational Autoencoder"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Recursos de clase"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 class resource Autoencoders (Serrano.Academy: AE variacional, espacio latente); Kingma and Welling, Auto-Encoding Variational Bayes, ICLR 2014 (arXiv:1312.6114)"
tags: [neural-networks-deep-learning, deep-learning, generative-models]
---
## Definition
A **variational autoencoder (VAE)** is a generative [[Autoencoder]]. It learns a latent-variable model
$$
\mathbf z\sim p(\mathbf z)=N(\mathbf 0,I_d),\qquad \mathbf x\mid\mathbf z\sim p_\theta(\mathbf x\mid\mathbf z),
$$
where the decoder network outputs the parameters of $p_\theta(\mathbf x\mid\mathbf z)$. It also learns an approximate posterior (the probabilistic encoder)
$$
q_\phi(\mathbf z\mid\mathbf x)=N\big(\boldsymbol\mu_\phi(\mathbf x),\ \operatorname{diag}\boldsymbol\sigma^2_\phi(\mathbf x)\big).
$$
Encoder and decoder are trained together to maximise the **evidence lower bound (ELBO)** on $\log p_\theta(\mathbf x)$:
$$
\mathcal L(\theta,\phi;\mathbf x)=\underbrace{\mathbb E_{q_\phi(\mathbf z\mid\mathbf x)}\big[\log p_\theta(\mathbf x\mid\mathbf z)\big]}_{\text{reconstruction}}-\underbrace{D_{KL}\big(q_\phi(\mathbf z\mid\mathbf x)\,\Vert\,p(\mathbf z)\big)}_{\text{regulariser}} .
$$
To **generate** new data, sample $\mathbf z\sim N(\mathbf 0,I)$ and decode it. In the course's words, new data are chosen from the latent space, a simplified version of the data space.

## Properties
<!-- ADDED: canonical, not in source notes; the class resource is conceptual -->
### Deriving the ELBO
For any $q$,
$$
\log p_\theta(\mathbf x)=\mathbb E_q\Big[\log\frac{p_\theta(\mathbf x,\mathbf z)}{q(\mathbf z\mid\mathbf x)}\Big]+D_{KL}\big(q(\mathbf z\mid\mathbf x)\,\Vert\,p_\theta(\mathbf z\mid\mathbf x)\big).
$$
This follows from writing $\log p(\mathbf x)=\log\frac{p(\mathbf x,\mathbf z)}{p(\mathbf z\mid\mathbf x)}$ and taking $\mathbb E_q$ after multiplying and dividing by $q$. The [[KL-divergence]] is $\ge0$, so the first term is a lower bound on $\log p_\theta(\mathbf x)$. It equals the bound only when $q$ is the true posterior. Splitting $p(\mathbf x,\mathbf z)=p(\mathbf x\mid\mathbf z)p(\mathbf z)$ gives the reconstruction − KL form above. Maximising the ELBO therefore fits the model and makes $q_\phi$ approximate the posterior at the same time: this is amortised variational inference.

### Reparameterisation trick
The reconstruction term is an expectation over $\mathbf z\sim q_\phi$, and sampling blocks gradients with respect to $\phi$. Writing
$$
\mathbf z=\boldsymbol\mu_\phi(\mathbf x)+\boldsymbol\sigma_\phi(\mathbf x)\odot\boldsymbol\varepsilon,\qquad\boldsymbol\varepsilon\sim N(\mathbf 0,I),
$$
moves the randomness into $\boldsymbol\varepsilon$, so $\mathbf z$ is a differentiable function of $\phi$, and one Monte Carlo sample per example gives an unbiased gradient for [[Backpropagation]].

### Closed-form KL term
For a diagonal Gaussian against $N(\mathbf 0,I)$:
$$
D_{KL}=\frac12\sum_{j=1}^{d}\big(\mu_j^2+\sigma_j^2-\log\sigma_j^2-1\big),
$$
which is $\ge0$ and equals $0$ only for $\mu_j=0$ and $\sigma_j=1$. With a Gaussian decoder of fixed variance, the reconstruction term is a scaled MSE. With a Bernoulli decoder it is binary [[Cross-Entropy Loss|cross-entropy]].

### Why it generates and a plain AE does not
A plain AE's codes can sit anywhere, with gaps, so decoding a random point often gives garbage. The KL term packs the encodings into a smooth region around the origin that overlaps the prior. Nearby codes then decode to similar outputs, interpolating between codes gives plausible blends, and prior samples land where the decoder was trained.

### Trade-offs
VAE samples tend to be blurrier than [[Generative Adversarial Network|GAN]] samples, because the Gaussian likelihood averages over possibilities. On the other hand a VAE gives an encoder, a likelihood bound and stable training. Weighting the KL term by $\beta>1$ (the $\beta$-VAE) encourages disentangled latent factors.

## Examples
One latent dimension with encoder output $\mu=0.5$ and $\sigma=0.8$: $D_{KL}=\frac12(0.25+0.64-\log0.64-1)=\frac12(0.25+0.64+0.446-1)=0.168$. A reparameterised sample with $\varepsilon=-1.2$ is $z=0.5+0.8(-1.2)=-0.46$.

## See also
[[Autoencoder]], [[Generative Adversarial Network]], [[KL-divergence]], [[Expectation-Maximization Algorithm]], [[Normal distribution]]
