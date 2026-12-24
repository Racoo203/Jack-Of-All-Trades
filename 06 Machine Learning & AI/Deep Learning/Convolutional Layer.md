---
title: "Convolutional Layer"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 4 - Aprendizaje profundo"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 07 Redes neuronales convolucionales (operador convolución, padding, stride, volúmenes, tamaños de entrada y salida, AlexNet); class resource Convolutional Networks (Serrano.Academy); Krizhevsky, Sutskever and Hinton, NIPS 2012"
tags: [neural-networks-deep-learning, deep-learning, computer-vision]
---
## Definition
**2-D discrete convolution** of an image $f$ with an $m\times m$ kernel $w$ (centred, $m=2a+1$):
$$
(w*f)(x,y)=\sum_{s=-a}^{a}\sum_{r=-a}^{a}w(s,r)\,f(x-s,\ y-r),
$$
and **cross-correlation** is $(w\star f)(x,y)=\sum_{s,r}w(s,r)\,f(x+s,\ y+r)$. Convolution equals correlation with the kernel **rotated 180°**. For symmetric kernels the two coincide, which is why they are often used interchangeably. This is the 2-D version of the operation in [[Convolution]].

A **convolutional layer** applies $K$ learnable kernels (filters, or neurons) of size $F\times F\times D$ to an input volume $W_{in}\times H_{in}\times D$, where the kernel depth matches the input depth $D$ (for example $D=3$ for RGB). Each kernel slides over the input with **stride** $S$ after **padding** $P$ pixels around the border. At each position it outputs a dot product plus a bias. Each kernel produces one 2-D **feature map** (activation map), and the $K$ maps are stacked into the output volume $W_{out}\times H_{out}\times K$. An activation (usually ReLU) is then applied element-wise.

Deep-learning libraries actually compute cross-correlation. Because the kernels are learned, the flip makes no difference.

## Properties
### Output size
For a square input with $W_{in}=H_{in}$:
$$
W_{out}=H_{out}=\frac{W_{in}-F+2P}{S}+1 .
$$
*Derivation.* After padding, the width is $W_{in}+2P$. A kernel of width $F$ fits in positions $0,S,2S,\dots$ as long as $kS+F\le W_{in}+2P$. The number of positions is $\lfloor(W_{in}+2P-F)/S\rfloor+1$. The course requires the division to be exact, otherwise the layer is not well defined, though libraries simply floor it. **"Same" padding** with $S=1$ needs $P=(F-1)/2$; **"valid"** means $P=0$.

### Parameters and weight sharing
A convolutional layer has $K(F^2D+1)$ parameters, and this does **not** depend on the image size. The same kernel is reused at every position (weight sharing), and each output depends only on an $F\times F$ patch (local connectivity, the *receptive field*). A dense layer mapping the same input to the same output would need $W_{in}H_{in}D\cdot W_{out}H_{out}K$ weights. Weight sharing also makes the layer **translation-equivariant**: shifting the input shifts the feature map.

### Padding types
- Zero padding fills the border with 0.
- Replicate padding copies the edge pixels.

Padding keeps border pixels in play and controls the output size.

### Convolution as a matrix product
Flattening the input and output turns the layer into $\mathbf y=C\mathbf x$, where $C$ is a sparse, banded (doubly block Toeplitz) matrix built from the kernel weights. This is why convolution is a linear map and why it is trained by ordinary [[Backpropagation]]. The gradient with respect to the kernel is itself a correlation of the input with the output gradient.

### Hierarchy of features
Stacked layers grow the receptive field: two $3\times3$ layers see a $5\times5$ patch with $2\cdot9=18$ weights per channel pair, instead of 25. Early layers detect edges and colours and later ones textures, parts and objects (pixel → edge → texture → motif → part → object).

## Examples
**AlexNet's first layer.** Input $227\times227\times3$, $K=96$ kernels with $F=11$, $S=4$, $P=0$: $W_{out}=(227-11)/4+1=55$. The paper's figure says $224$, which gives $(224-11)/4+1=54.25$, not an integer, so $227$ must be the real input size. Parameters: $96(11^2\cdot3+1)=34{,}944$.

**Same padding.** A $32\times32\times3$ CIFAR image with $K=32$, $F=3$, $P=1$, $S=1$ gives $32\times32\times32$, with $32(27+1)=896$ parameters.

**By hand.** $f=\begin{pmatrix}1&2&0\\0&1&3\\2&1&0\end{pmatrix}$ with correlation kernel $w=\begin{pmatrix}1&0\\0&-1\end{pmatrix}$, $S=1$, $P=0$ gives a $2\times2$ map: $(1-1,\ 2-3,\ 0-1,\ 1-0)=\begin{pmatrix}0&-1\\-1&1\end{pmatrix}$.

## See also
[[Convolutional Neural Networks]], [[Convolution]], [[Backpropagation]], [[Activation functions]], [[Batch Normalization]], [[Dot Product]]
