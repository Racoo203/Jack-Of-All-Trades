---
title: "Autoencoder"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 4 - Aprendizaje profundo"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 08 Otros modelos de aprendizaje profundo (codificadores automáticos: componentes, hiperparámetros, aplicaciones, tipos); class resource Autoencoders (Serrano.Academy, 2x2 image example); Actividad 6 (Keras blog, Building Autoencoders in Keras); Baldi and Hornik, Neural Networks 2 (1989)"
tags: [neural-networks-deep-learning, deep-learning, unsupervised-learning, dimension-reduction]
---
## Definition
An **autoencoder (AE)** is a neural network trained, without labels, to reproduce its input at its output through a narrow intermediate representation. It has two parts:
- **Encoder** $E$: maps the input to a **code** (latent representation) $\mathbf s=E(\mathbf x)\in\mathbb R^d$, with $d$ much smaller than the input dimension $n$. The code layer is the **bottleneck**.
- **Decoder** $D$: reconstructs the input from the code, $\mathbf o=D(\mathbf s)$.

Both are networks trained jointly by [[Backpropagation]] to minimise a reconstruction loss $\mathcal L(\mathbf x,D(E(\mathbf x)))$ over the data. Because the code is too small to copy the input, the network has to learn the data's main regularities.

**Hyperparameters (course list):**
- **code size**: smaller means more compression;
- **number of layers**: as deep as needed;
- **nodes per layer**: in a *stacked* AE the layers shrink through the encoder and grow back symmetrically in the decoder;
- **loss**: binary [[Cross-Entropy Loss|cross-entropy]] when inputs lie in $[0,1]$ (for example pixel intensities), otherwise MSE.

## Properties
### Linear autoencoder = PCA
<!-- ADDED: canonical, not in source notes -->
With linear encoder and decoder ($\mathbf s=A\mathbf x$, $\mathbf o=B\mathbf s$) and squared-error loss on centred data, the optimal reconstruction $BA\mathbf x$ is the orthogonal projection onto the span of the top $d$ principal components (Baldi and Hornik, 1989). The minimum of $\sum_i\lVert\mathbf x_i-BA\mathbf x_i\rVert^2$ over rank-$d$ maps $BA$ is the Eckart-Young best rank-$d$ approximation, given by the [[Singular Value Decomposition]]. The AE recovers the subspace but not necessarily the orthonormal principal axes themselves. Nonlinear activations let an AE learn curved manifolds, making it a nonlinear generalisation of [[Principal Component Analysis]].

### Types
1. **Vanilla:** one hidden (code) layer, for example trained with Adam on MSE.
2. **Multilayer (stacked, deep):** several dense layers on each side.
3. **Convolutional:** conv and pooling layers downsample images to a compact feature volume, and upsampling or transposed-conv layers reconstruct them.
4. **Regularised:** the loss rewards properties beyond copying:
   - **Denoising AE:** corrupt the input, $\tilde{\mathbf x}=\mathbf x+\text{noise}$, and train to output the clean $\mathbf x$. The network learns to project noisy points back onto the data manifold.
   - **Sparse AE:** add a sparsity penalty on the code (an $L_1$ term, or a KL penalty towards a small average activation), so that few code units fire. The result is a good feature extractor for later classification.
5. **Variational:** a probabilistic, generative version (see [[Variational Autoencoder]]).

### Applications
- Dimension reduction, assuming the data's intrinsic dimension is much lower than its apparent one.
- Denoising.
- Feature extraction for a downstream model.
- Image completion and editing, such as filling missing parts.
- Anomaly detection: a high reconstruction error flags inputs unlike the training data.
- Sequence-to-sequence models (LSTM encoder–decoder) and [[Recommender Systems]].

Autoencoders do not compete with JPEG as general image compressors, because they only work on the kind of data they were trained on.

## Examples
**Serrano's 2×2 images.** Each image has 4 pixel intensities, but in the data set the two diagonals are always equal: red = green and blue = yellow. So 2 numbers describe every image, and the latent space is 2-D. An encoder that averages each diagonal pair, $s_1=\frac12(x_1+x_4)$ and $s_2=\frac12(x_2+x_3)$, and a decoder that copies each $s$ back to its pair, reconstruct every data-set image exactly. Given a noisy image whose diagonal values differ, the same AE outputs the nearest data-set image, which is denoising.

**Keras (Actividad 6).** A dense AE $784\to32\to784$ on MNIST with sigmoid output and binary cross-entropy compresses each image $24.5\times$.

## See also
[[Variational Autoencoder]], [[Principal Component Analysis]], [[Singular Value Decomposition]], [[Fully-connected Neural Networks]], [[Convolutional Neural Networks]], [[Generative Adversarial Network]]
