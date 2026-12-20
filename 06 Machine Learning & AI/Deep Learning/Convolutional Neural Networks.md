---
title: "Convolutional Neural Networks"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 4 - Aprendizaje profundo"
level: BSc
status: seeding
confidence: 0
source: mixed
source_ref: "TC2035 decks 06 Aprendizaje profundo and 07 Redes neuronales convolucionales; notebooks LeNet_5_Digits_MNIST, mnist_convnet, VGG_CNN_Act00-07; class resource Convolutional Networks (Serrano.Academy); Simonyan and Zisserman, VGG (2014)"
tags: [neural-networks-deep-learning, deep-learning, computer-vision]
---
## Definition
A **convolutional neural network (CNN)** is a feedforward network for grid-structured data (images, also spectrograms and time series). It interleaves:
1. **Convolutional layers**: $K$ learned filters produce a volume of feature maps (see [[Convolutional Layer]]).
2. **ReLU**: an element-wise [[Activation functions|activation]], giving a rectified feature map.
3. **Pooling layers**: downsample each feature map independently.
4. **Flatten**: reshape the last $W\times H\times D$ volume into a vector. It has no parameters.
5. **Fully-connected (dense) layers**: a [[Fully-connected Neural Networks|MLP]] on the flattened features. Usually 1 or 2 before the output.
6. **Output layer**: $M$ units with [[Softmax Function|softmax]] for $M$ classes.

A typical pattern is [(CONV → ReLU) × 2 or more → POOL] × $N$ → FLATTEN → (FC → ReLU) × 1–2 → FC → softmax. The total number of CONV+ReLU+POOL layers ranges from about 5 to 30 or more, depending on the problem. All weights are fitted by [[Backpropagation]]. Once the network switches to FC layers, no convolutional layer follows.

## Properties
### Pooling
**Max pooling** takes the maximum of each $F\times F$ window, and **average pooling** takes the mean. For an input $W_{in}\times H_{in}\times D$ with window $F$ and stride $S$:
$$
W_{out}=\frac{W_{in}-F}{S}+1,\qquad D_{out}=D .
$$
Pooling has no learnable parameters. The usual setting is $F=2$, $S=2$ (non-overlapping), which halves the width and height. AlexNet used $F=3$, $S=2$ (overlapping) on its larger volumes. Pooling reduces computation and adds a little invariance to small translations.

### Why convolution beats a dense network on images
- Local connectivity and weight sharing cut the parameter count by orders of magnitude (see [[Convolutional Layer]]).
- They build in translation equivariance.
- Stacking builds a hierarchy of features: pixel → edge → texture → motif → part → object.

A dense layer on a $224\times224\times3$ image with 1,000 units already has about $1.5\times10^8$ weights.

### Classic architectures
- **LeNet-5** (LeCun et al., 1998): conv5 → pool → conv5 → pool → FC120 → FC84 → 10, for handwritten digits. It is the course notebook on Digits-MNIST.
- **AlexNet** (2012): 5 conv + 3 FC layers, ReLU, dropout, GPU training. It won ImageNet 2012 and started the deep-learning boom. See [[Convolutional Layer]] for the 227/224 input-size discrepancy.
- **VGG** (2014): blocks of $3\times3$ convolutions (same padding) followed by $2\times2$ max pooling, doubling the filters after each block (32 → 64 → 128). The course design activities are built on it.

### Design log from the VGG activities (Fashion-MNIST / CIFAR-style data)
- **Act 1, batch size:** trades gradient noise against throughput (see [[Stochastic Gradient Descent]]).
- **Act 2, more training and validation data:** the most reliable cure for overfitting.
- **Act 3, L1/L2 weight decay:** shrinks the weights (see [[Regularization]]).
- **Act 4, more convolutional blocks:** more capacity and a larger receptive field.
- **Act 5, [[Dropout]] with 3 blocks:** closes the gap between training and validation accuracy.
- **Act 6, + [[Batch Normalization]]:** faster, more stable training.
- **Act 7, + data augmentation:** random flips, shifts, rotations and zooms of the training images enlarge the data set with label-preserving transforms, so the network learns the invariances.

Each change is judged on the validation curves, not the training accuracy.

### History
<!-- UNVERIFIED: deck 06 says Yann LeCun developed "the first CNN, LeNet" in 1988. Fukushima's Neocognitron (1980) introduced convolution and pooling-like layers without backprop; LeCun et al. published the backprop-trained zip-code network in 1989 and LeNet-5 in 1998. Check which network the slide means. -->
Convolutional ideas go back to Fukushima's Neocognitron (1980). LeCun's backprop-trained networks for postal codes date from the late 1980s, and LeNet-5 from 1998. CNNs took over computer vision after AlexNet in 2012.

## Examples
**Parameter count of a small CNN for $28\times28\times1$ Fashion-MNIST:**

| layer | output | parameters |
|---|---|---|
| Conv 32 @ $3\times3$, valid | $26\times26\times32$ | $32(9+1)=320$ |
| MaxPool $2\times2$ | $13\times13\times32$ | 0 |
| Conv 64 @ $3\times3$, valid | $11\times11\times64$ | $64(9\cdot32+1)=18{,}496$ |
| MaxPool $2\times2$ | $5\times5\times64$ | 0 |
| Flatten | 1600 | 0 |
| Dropout 0.5 | 1600 | 0 |
| Dense 10, softmax | 10 | $10(1600+1)=16{,}010$ |

The total is $34{,}826$ parameters, the Keras `mnist_convnet` architecture. The pool after $11\times11$ gives $\lfloor(11-2)/2\rfloor+1=5$; Keras floors the division.

## See also
[[Convolutional Layer]], [[Fully-connected Neural Networks]], [[Batch Normalization]], [[Dropout]], [[Regularization]], [[Softmax Function]], [[Neural Networks]]
