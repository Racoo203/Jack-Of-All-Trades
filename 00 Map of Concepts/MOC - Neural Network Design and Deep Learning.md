---
subject: Neural Network Design and Deep Learning
type: MOC
course_code: TC2035
course_name_es: "Diseño de redes neuronales y aprendizaje profundo"
domain: multiple
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - neural-networks-deep-learning
---
## Where the notes live

A five-week Tec class taught in Spanish. Its challenge (situación problema) was Fashion-MNIST: classify or cluster 28×28 greyscale images of clothing into 10 classes. Notes are filed by concept:

- `06 Machine Learning & AI/Deep Learning/`: flat folder holding the network notes, including competitive learning (SOM, LVQ)
- `04 Optimization & Control/Nonlinear Programming/Unconstrained Methods/`: [[Stochastic Gradient Descent]] and [[Adam Optimizer]], beside [[Steepest Descent]] and [[Nesterov Momentum]]
- notes from other courses that this class extended: [[Fully-connected Neural Networks]], [[Regularization]], [[Train-Validation-Test Split]], [[Logistic Regression]] (TC2004B); [[Vanishing Gradient Problem]], [[Recurrent Neural Networks]] (MA3001B); [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]] (MA2003B). They keep their original course code and carry a section headed "(TC2035)".

New notes carry `course_code: TC2035` and the tag `neural-networks-deep-learning`.

```base
views:
  - type: table
    name: "Neural Network Design and Deep Learning notes"
    filters:
      and:
        - 'note.course_code == "TC2035"'
    groupBy:
      property: note.course_unit
      direction: ASC
    order:
      - file.name
      - note.status
```

## Concept narrative

The class starts from one artificial neuron: a weighted sum of the inputs plus a bias, passed through an activation. The perceptron learns a separating line for linearly separable data, and stacking neurons into layers gives the multilayer perceptron. By the universal approximation theorem, one wide hidden layer can already approximate any continuous function. Softmax turns the last layer's scores into class probabilities.

Learning means choosing a loss (squared or absolute error for regression, hinge or cross-entropy for classification) and minimising it by gradient descent. Backpropagation computes all the gradients in one backward pass, and stochastic or mini-batch updates, momentum, RMSprop and Adam make that practical. Training is judged on validation data: over- and underfitting, a train/validation/test split, and normalised inputs. Competitive learning is the unsupervised branch: k-means, self-organizing maps and learning vector quantization.

Deep learning took off with GPUs, large data sets and fixes for vanishing gradients (ReLU, better initialisation, adaptive optimisers, batch normalization). Convolutional networks stack convolution, ReLU and pooling, then flatten into dense layers with a softmax head. The VGG design activities tune batch size, data size, L1/L2, blocks, dropout, batch norm and augmentation. The last module covers autoencoders and recurrent networks (RNN, LSTM). The class resources add variational autoencoders and GANs.

## Concept map

### Módulo 2: Redes neuronales (fundamentos)
- [[Neural Networks]]: neuron $y=f(\mathbf w^\top\mathbf x)$ with $x_0=1$; layers; McCulloch-Pitts; the ten popular architectures (RBFN, RBM and DBN are described here)
- [[Perceptron]]: $\mathbf w\leftarrow\mathbf w+\eta(t-y)\mathbf x$; converges if the data are linearly separable; cannot learn XOR
- [[Fully-connected Neural Networks]]: MLP; parameter counting $\sum_\ell (n_{\ell-1}+1)n_\ell$
- [[Universal Approximation Theorem]]: one hidden layer, enough units, any continuous function on a compact set
- [[Activation functions]]: step, logistic, tanh, Gaussian, ReLU family, ELU, softplus
- [[Softmax Function]]: $s_k=e^{z_k}/\sum_j e^{z_j}$

### Módulo 3: Aprendizaje y entrenamiento de redes neuronales
- [[Loss Functions (Neural Networks)]]: SSE, MSE, RMSE, MAE, hinge
- [[Cross-Entropy Loss]]: $-\sum_k y_k\log\hat y_k$; with softmax its gradient is $\hat{\mathbf y}-\mathbf y$
- [[Stochastic Gradient Descent]]: batch / stochastic / mini-batch, epochs, learning-rate decay, momentum
- [[Adam Optimizer]]: RMSprop + momentum + bias correction
- [[Backpropagation]]: chain rule on the computation graph, delta recursion
- [[Train-Validation-Test Split]]: 60/20/20 versus 98/1/1; stratified
- [[Regularization]]: weight decay, dropout, batch norm, augmentation, early stopping
- [[Logistic Regression]]: the single-neuron special case (Actividad 1)

### Módulo 3: Aprendizaje competitivo
- [[Competitive Learning]]: winner-take-all versus soft competition
- [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]]: batch and online k-means
- [[Self-Organizing Map]]: BMU, shrinking neighbourhood, topology preservation
- [[Learning Vector Quantization]]: supervised prototypes; move towards if the class matches, away if not

### Módulo 4: Aprendizaje profundo y CNN
- [[Vanishing Gradient Problem]]: $\sigma'\le 1/4$; the remedies that enabled deep nets
- [[Convolutional Layer]]: output size $(W-F+2P)/S+1$; $K(F^2D+1)$ parameters
- [[Convolutional Neural Networks]]: conv–ReLU–pool blocks, flatten, dense, softmax; LeNet-5, AlexNet, VGG
- [[Batch Normalization]]: $\gamma\hat x+\beta$; moving statistics are not trained
- [[Dropout]]: random masking, inverted scaling

### Módulo 4: Otros modelos de aprendizaje profundo
- [[Autoencoder]]: encoder → code → decoder; denoising, sparse, convolutional
- [[Recurrent Neural Networks]]: $s_t=f(Ux_t+Ws_{t-1})$, $o_t=\mathrm{softmax}(Vs_t)$; BPTT
- [[Long Short-Term Memory]], [[Gated Recurrent Units]] (MA3001B notes; module 4 adds nothing beyond them)

### Recursos de clase
- [[Variational Autoencoder]]: ELBO = reconstruction − KL; reparameterisation
- [[Generative Adversarial Network]]: minimax game; $D^*=p_{data}/(p_{data}+p_g)$
- Deep RL deck: Bellman equation and discounting on a grid world, already in [[Bellman equation]] and [[Deep Reinforcement Learning]]
- Intro deck mentions [[Transformer]] and [[Self-Attention]] (MA3001B notes)

## Key dependency chains

```
Neural Networks -> Perceptron -> Fully-connected Neural Networks -> Universal Approximation Theorem
Activation functions -> Softmax Function -> Cross-Entropy Loss
Loss Functions (NN) + Chain Rule -> Backpropagation -> SGD -> Adam
Backpropagation -> Vanishing Gradient Problem -> (ReLU, init, Batch Normalization, Adam)
Convolution (1-D) -> Convolutional Layer -> Convolutional Neural Networks <- Dropout, Batch Normalization
Competitive Learning -> online k-means -> Self-Organizing Map ; -> Learning Vector Quantization (supervised)
Fully-connected NN -> Autoencoder -> Variational Autoencoder (+ KL-divergence)
Fully-connected NN -> Generative Adversarial Network (+ JS divergence)
Backpropagation -> Recurrent Neural Networks (BPTT) -> LSTM / GRU
```

## Exam focus

- Counting parameters: an MLP from layer sizes, a conv layer from $K,F,D$, the Keras summary (including BN's non-trainable half).
- Convolution and pooling output sizes; checking that the result is an integer (AlexNet's 227).
- Softmax and the cross-entropy and hinge losses on a small worked example.
- Batch versus mini-batch versus stochastic gradient descent; momentum; why Adam is the default.
- One forward and backward pass by hand.
- Over- and underfitting from training and validation curves; the regularisers used in the VGG activities.
- SOM and LVQ update rules, one step by hand.
- Project: a deep model for Fashion-MNIST (CNN), with design changes justified by validation results.

## Glossary (ES → EN)

| Español | English note |
|---|---|
| Neurona artificial, red neuronal | [[Neural Networks]] |
| Perceptrón, regla de aprendizaje del perceptrón | [[Perceptron]] |
| Perceptrón multicapa (MLP), red feedforward | [[Fully-connected Neural Networks]] |
| Teorema de aproximación universal | [[Universal Approximation Theorem]] |
| Función de activación, función escalón, sigmoide | [[Activation functions]] |
| Función Softmax | [[Softmax Function]] |
| Función de costo / pérdida, error cuadrático medio, pérdida de bisagra | [[Loss Functions (Neural Networks)]] |
| Entropía cruzada binaria / categórica | [[Cross-Entropy Loss]] |
| Gradiente descendente estocástico, por lotes, por mini-lotes | [[Stochastic Gradient Descent]] |
| Tasa de aprendizaje, decaimiento, momentum | [[Stochastic Gradient Descent]] |
| Optimizadores RMSprop, Adam | [[Adam Optimizer]] |
| Retropropagación | [[Backpropagation]] |
| Sobreajuste, subajuste | [[Bias-Variance Tradeoff]] |
| Desvanecimiento / explosión del gradiente | [[Vanishing Gradient Problem]] |
| Aprendizaje competitivo | [[Competitive Learning]] |
| Mapas autoorganizados, mapas de Kohonen | [[Self-Organizing Map]] |
| Cuantificación vectorial de aprendizaje | [[Learning Vector Quantization]] |
| Operador convolución, relleno (padding), paso (stride) | [[Convolutional Layer]] |
| Red neuronal convolucional, agrupación (pooling), aplanado | [[Convolutional Neural Networks]] |
| Normalización por lotes | [[Batch Normalization]] |
| Abandono (dropout) | [[Dropout]] |
| Codificador automático (autoencoder) | [[Autoencoder]] |
| Autoencoder variacional | [[Variational Autoencoder]] |
| Redes generativas antagónicas | [[Generative Adversarial Network]] |
| Red neuronal recurrente, retropropagación en el tiempo | [[Recurrent Neural Networks]] |
| Memoria a corto y largo plazo | [[Long Short-Term Memory]] |

## Open questions

- [ ] Batch-normalization placement: the deck says BN after ReLU gives better results; the original paper (Ioffe and Szegedy 2015) puts it before the nonlinearity. Marked UNVERIFIED in [[Batch Normalization]].
- [ ] CNN history: the deck dates "the first CNN, LeNet" to 1988. Fukushima's Neocognitron (1980) came first, and LeCun et al. published the zip-code network in 1989. Marked UNVERIFIED in [[Convolutional Neural Networks]].
- [ ] RBM, DBN and RBF networks get one slide each, so they are paragraphs in [[Neural Networks]] (Raúl's decision, 2026-12-20). Give them notes of their own if a later course covers them.
- [ ] Not ingested: the Actividad 3 quiz (no file in Resources/), the final exam, the video links in the `_Links` file, and the Fashion-MNIST images and CSV datasets (data only).
