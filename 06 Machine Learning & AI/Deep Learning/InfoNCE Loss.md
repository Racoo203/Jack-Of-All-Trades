---
title: "InfoNCE Loss"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Taller Text Embeddings"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): text-embeddings slides; van den Oord, Li and Vinyals (2018)"
tags: [models-tda, deep-learning, contrastive-learning]
---

## Definition
The **InfoNCE loss** trains an [[Embeddings|embedding model]] contrastively. For a query $q$, one positive (relevant) passage $d^+$ and $B-1$ negatives $d_1^-,\dots,d_{B-1}^-$, with temperature $\tau>0$,
$$
\mathcal L_{\text{InfoNCE}}=-\log\frac{\exp\big(\cos(q,d^+)/\tau\big)}{\exp\big(\cos(q,d^+)/\tau\big)+\sum_{j=1}^{B-1}\exp\big(\cos(q,d_j^-)/\tau\big)} .
$$
It is the cross-entropy of a $B$-way classification in which the model must pick the positive among the candidates, using the scaled similarities as logits (a softmax over candidates).

## Properties
<!-- ADDED: canonical, not in course sources -->
### Gradient: pull the positive, push the negatives
Write $s_0=\cos(q,d^+)/\tau$, $s_j=\cos(q,d_j^-)/\tau$ and $p_j=e^{s_j}/\sum_k e^{s_k}$. Then
$$
\frac{\partial\mathcal L}{\partial s_0}=p_0-1\le 0,\qquad \frac{\partial\mathcal L}{\partial s_j}=p_j\ge0\quad (j\ge1),
$$
so gradient descent raises the positive's similarity and lowers each negative's in proportion to how much probability that negative currently takes. Negatives that are already far away contribute almost nothing.

### Temperature
A small $\tau$ sharpens the softmax and concentrates the gradient on the hardest negatives; a large $\tau$ spreads it evenly. Since cosines lie in $[-1,1]$, without a small temperature the logits would be too close together to give a confident classification; typical values are around $0.01$ to $0.1$.

### Negatives
- **In-batch negatives:** the positives of the other queries in the mini-batch serve as negatives at no extra encoding cost; this needs large batches (hundreds or more) for enough contrast.
- **Hard negatives:** passages that share words with the query but are not relevant (mined with a lexical retriever such as BM25). They stop the model from relying on keyword overlap.

### Mutual-information view
<!-- ADDED: canonical, not in course sources -->
The name comes from noise-contrastive estimation: with $B$ candidates, $\log B-\mathcal L_{\text{InfoNCE}}$ in expectation is a lower bound on the mutual information between query and positive, so the bound can never exceed $\log B$. This is another reason large batches help.

## Examples
Positive cosine $0.8$, negatives $0.3,0.1,0.5$. With $\tau=1$ the loss is $1.045$, close to $\log 4=1.386$ (chance level for 4 candidates), since the logits barely differ. With $\tau=0.05$ the logits become $16,6,2,10$ and the loss drops to $0.0025$: the same similarities now give a confident, nearly correct classification.

## See also
[[Embeddings]], [[Transformer]], [[Self-Attention]], [[Retrieval Evaluation Metrics]], [[Shannon entropy]]
