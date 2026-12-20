---
title: "Backpropagation"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 3 - Entrenamiento de redes neuronales"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 04 Entrenamiento de redes neuronales (retropropagación, derivadas en grafos, algoritmo de Russell & Norvig 3e); notebook backpropagation.ipynb; Nielsen, Neural Networks and Deep Learning ch. 2"
tags: [neural-networks-deep-learning, deep-learning, training]
---
## Definition
**Backpropagation** (backward propagation of errors) computes the gradient of a scalar loss $\mathcal L$ with respect to every parameter of a network, in one forward pass and one backward pass. It applies the [[Chain Rule (Multivariable)|chain rule]] on the network's **computation graph**, from the output back to the inputs, reusing intermediate derivatives. It is reverse-mode automatic differentiation. The gradient it returns is then used by an optimiser such as [[Stochastic Gradient Descent]].

**Algorithm (course outline):**
1. **Forward pass.** Compute every layer's linear combination $\mathbf z^{(\ell)}$ and activation $\mathbf h^{(\ell)}$ for the training examples, and store them.
2. **Output error.** Compare the output with the target $t$ through the chosen loss ([[Loss Functions (Neural Networks)]]).
3. **Output-layer derivatives.** Compute $\boldsymbol\delta^{(L)}=\partial\mathcal L/\partial\mathbf z^{(L)}$ and from it the gradients of the weights between the last hidden layer and the output.
4. **Backward pass.** For each hidden layer $L-1,\dots,1$, compute $\boldsymbol\delta^{(\ell)}$ from $\boldsymbol\delta^{(\ell+1)}$ and the gradients of the weights entering that layer.
5. **Update.** Adjust every weight to reduce the error, for example $w\leftarrow w-\eta\,\partial\mathcal L/\partial w$.
6. Repeat over the training pairs, mini-batches and epochs.

## Properties
### Layer recursions
With $\mathbf z^{(\ell)}=W^{(\ell)}\mathbf h^{(\ell-1)}+\mathbf b^{(\ell)}$ and $\mathbf h^{(\ell)}=g(\mathbf z^{(\ell)})$:
$$
\begin{aligned}
\boldsymbol\delta^{(L)}&=\nabla_{\mathbf h^{(L)}}\mathcal L\odot g'(\mathbf z^{(L)}),\qquad
\boldsymbol\delta^{(\ell)}=\big(W^{(\ell+1)\top}\boldsymbol\delta^{(\ell+1)}\big)\odot g'(\mathbf z^{(\ell)}),\\
\frac{\partial\mathcal L}{\partial W^{(\ell)}}&=\boldsymbol\delta^{(\ell)}\mathbf h^{(\ell-1)\top},\qquad
\frac{\partial\mathcal L}{\partial\mathbf b^{(\ell)}}=\boldsymbol\delta^{(\ell)} .
\end{aligned}
$$
The derivation and a worked numeric pass are in [[Fully-connected Neural Networks]]. In the Russell and Norvig notation used by the course, $\Delta_j=g'(in_j)\sum_k w_{j,k}\Delta_k$ for a hidden unit $j$ and $w_{i,j}\leftarrow w_{i,j}+\alpha\,a_i\Delta_j$. Their $\Delta$ is $-\delta$ for the squared-error loss, so the update has a plus sign.

### Why reverse mode
A network maps many inputs (parameters, $P$ of them) to one output (the loss). Forward-mode differentiation needs one pass per parameter, $O(P)$ passes. Reverse mode gets all $P$ partial derivatives in one backward pass, whose cost is a small constant multiple (about 2–3×) of the forward pass. The price is memory: every intermediate activation of the forward pass must be stored.

### Local gradients on a graph
Each node only needs its own local derivative. At a node $v=u_1+u_2$ the incoming gradient is copied to both inputs. At $v=u_1u_2$ each input receives the gradient times the other input. When a value feeds several nodes, its gradients from all of them are added (the multivariable chain rule).

### Failure modes
Products of many local derivatives can shrink or blow up: the [[Vanishing Gradient Problem]]. With sigmoid units each factor $g'\le1/4$. Recurrent networks are trained by backpropagation through time on the unrolled graph (see [[Recurrent Neural Networks]]).

## Examples
**Course example: derivatives on a graph.** $f(a,b,c)=3(a+bc)$, decomposed as $u=bc$, $v=a+u$, $f=3v$. Local derivatives: $\frac{df}{dv}=3$, $\frac{dv}{da}=\frac{dv}{du}=1$, $\frac{du}{db}=c$, $\frac{du}{dc}=b$. Backward:
$$
\frac{df}{da}=3\cdot1=3,\qquad \frac{df}{db}=3\cdot1\cdot c=3c,\qquad \frac{df}{dc}=3\cdot1\cdot b=3b .
$$
At $(a,b,c)=(5,3,2)$: forward $u=6$, $v=11$, $f=33$; backward $(3,\ 6,\ 9)$. Check: raising $c$ by $0.01$ changes $f$ by $3\cdot3\cdot0.01=0.09$.

## See also
[[Fully-connected Neural Networks]], [[Chain Rule (Multivariable)]], [[Gradient]], [[Stochastic Gradient Descent]], [[Vanishing Gradient Problem]], [[Cross-Entropy Loss]]
