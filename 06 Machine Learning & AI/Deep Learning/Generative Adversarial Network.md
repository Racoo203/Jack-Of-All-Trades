---
title: "Generative Adversarial Network"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Recursos de clase"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 class resource Generative Adversarial Networks (Serrano.Academy, Slanted Land 2x2 example); deck 06 Aprendizaje profundo (GAN); Goodfellow et al., Generative Adversarial Nets, NIPS 2014"
tags: [neural-networks-deep-learning, deep-learning, generative-models]
---
## Definition
A **generative adversarial network (GAN)** trains two networks against each other:
- the **generator** $G$ maps random noise $\mathbf z\sim p_z$ (for example uniform or Gaussian) to a fake sample $G(\mathbf z)$;
- the **discriminator** $D$ maps a sample to the probability $D(\mathbf x)$ that it is real rather than generated.

They play the minimax game
$$
\min_G\max_D\ V(D,G)=\mathbb E_{\mathbf x\sim p_{data}}\big[\log D(\mathbf x)\big]+\mathbb E_{\mathbf z\sim p_z}\big[\log\big(1-D(G(\mathbf z))\big)\big].
$$
$D$ is a binary classifier trained with [[Cross-Entropy Loss|binary cross-entropy]] (real = 1, fake = 0), and $G$ is trained to fool it. In the course analogy, the generator is a forger making fake paintings and the discriminator is a police officer trying to catch them. Each time the forger is caught, it improves, until the fakes are indistinguishable.

## Properties
<!-- ADDED: canonical, not in source notes; the course covers GANs conceptually -->
### Optimal discriminator
For fixed $G$ with sample distribution $p_g$, write $V=\int\big[p_{data}(\mathbf x)\log D(\mathbf x)+p_g(\mathbf x)\log(1-D(\mathbf x))\big]d\mathbf x$. Pointwise, $a\log y+b\log(1-y)$ is maximised at $y=a/(a+b)$ (set the derivative $a/y-b/(1-y)$ to zero). Hence
$$
D^*_G(\mathbf x)=\frac{p_{data}(\mathbf x)}{p_{data}(\mathbf x)+p_g(\mathbf x)} .
$$

### The generator minimises a Jensen-Shannon divergence
Substituting $D^*$, with $m=\tfrac12(p_{data}+p_g)$:
$$
V(D^*_G,G)=\mathbb E_{p_{data}}\Big[\log\frac{p_{data}}{2m}\Big]+\mathbb E_{p_g}\Big[\log\frac{p_g}{2m}\Big]=-\log4+2\,\mathrm{JSD}(p_{data}\,\Vert\,p_g),
$$
where $\mathrm{JSD}(p\Vert q)=\tfrac12D_{KL}(p\Vert m)+\tfrac12D_{KL}(q\Vert m)$ (see [[KL-divergence]]). JSD is $\ge0$ and equals $0$ if and only if $p_g=p_{data}$. So the global optimum of the game is $p_g=p_{data}$, where $D^*\equiv\tfrac12$ and $V=-\log4$.

### Training in practice
Alternate the two players, each with mini-batch [[Stochastic Gradient Descent|SGD]] or Adam:
1. Update $D$ on a batch of real samples (label 1) and a batch of $G(\mathbf z)$ (label 0).
2. Update $G$ through the frozen $D$. Use the **non-saturating** loss: maximise $\log D(G(\mathbf z))$ instead of minimising $\log(1-D(G(\mathbf z)))$. Early in training $D$ easily rejects the fakes, and the original term then has a vanishing gradient.

### Failure modes
- **Mode collapse**: $G$ produces only a few kinds of output that fool $D$.
- **Oscillation and non-convergence**: the game has no loss that decreases monotonically.
- **A discriminator that is too strong** gives no useful signal.

Fixes include Wasserstein GANs, feature matching and spectral normalisation. Unlike a [[Variational Autoencoder]], a GAN gives no encoder and no likelihood, but its samples are usually sharper.

### Applications (course list)
Realistic faces and characters, super-resolution of astronomical images and game textures, 3-D object rendering, and fake-image generation and detection (together with [[Convolutional Neural Networks|CNNs]] and LSTMs).

## Examples
**Slanted Land (Serrano).** The screens are $2\times2$ pixels with values in $[0,1]$ (1 = dark), and a "face" has dark pixels on the anti-diagonal and light ones on the diagonal.
- **Discriminator:** one neuron adds the anti-diagonal pixels, subtracts the diagonal ones and applies a sigmoid. A face scores high (probability above $0.5$), noise scores low.
- **Generator:** one neuron per pixel takes a random $z\in[0,1]$. It uses large positive weights and biases for the anti-diagonal pixels and negative ones for the diagonal, followed by a sigmoid, so every output looks like a face.
- **Training:** both are trained by gradient descent on the log-losses above until the discriminator can no longer tell generated faces from real ones.

## See also
[[Variational Autoencoder]], [[Autoencoder]], [[Cross-Entropy Loss]], [[KL-divergence]], [[Convolutional Neural Networks]], [[Neural Networks]]
