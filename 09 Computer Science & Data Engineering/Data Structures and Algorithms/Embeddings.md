---
title: "Embeddings"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Taller Text Embeddings"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): text-embeddings slides; Reimers and Gurevych, Sentence-BERT (2019)"
tags: [models-tda, embeddings, vector-search]
---

## Definition
A **text embedding model** with parameters $\theta$ is a function
$$
f_\theta:\Sigma^*\to\mathbb R^{d}
$$
from finite strings over an alphabet $\Sigma$ to fixed-dimension vectors (in practice $d$ between 384 and 3072), trained so that semantic similarity between texts becomes geometric proximity between their vectors. The representation is dense and distributed: no single coordinate stands for a human-readable attribute. A modern model factors as
$$
f_\theta=\operatorname{norm}\circ\operatorname{pool}\circ\operatorname{Enc}_\theta\circ\tau ,
$$
with a tokenizer $\tau$ (BPE or WordPiece) mapping text to tokens $(t_1,\dots,t_n)$, a [[Transformer]] encoder producing contextual token vectors $H=[h_1,\dots,h_n]^\top\in\mathbb R^{n\times d}$, a pooling step, and $L_2$ normalisation.

**Mean pooling** averages the token vectors over the non-padding positions, with mask $m_i\in\{0,1\}$:
$$
z=\frac{\sum_{i=1}^n m_i h_i}{\sum_{i=1}^n m_i},\qquad e=\frac{z}{\lVert z\rVert_2}\in S^{d-1}=\{x\in\mathbb R^d:\lVert x\rVert_2=1\}.
$$
All normalised embeddings lie on the unit sphere.

## Properties
### On the sphere, three scores give one ranking
For unit vectors $u,v$,
$$
\lVert u-v\rVert_2^2=\lVert u\rVert^2-2\langle u,v\rangle+\lVert v\rVert^2=2-2\langle u,v\rangle=2-2\cos(u,v).
$$
So $\arg\max_v\cos(u,v)=\arg\max_v\langle u,v\rangle=\arg\min_v\lVert u-v\rVert_2$: cosine similarity, [[Dot Product|dot product]] and Euclidean distance give the same top-$k$ ranking, and the dot product is the cheapest to compute. Without normalisation the three rankings can differ.

### Similarity versus metric
Cosine similarity is not a [[Metric Space|metric]] (see [[Distance and Similarity Measures in Data Science]]); the angular distance $\arccos(\cos(u,v))/\pi\in[0,1]$ is, being the geodesic distance on the sphere. Index structures that prune with the triangle inequality (KD-trees, VP-trees) need a true metric.

<!-- ADDED: canonical, not in course sources -->
### Random directions are nearly orthogonal in high dimension
If $u$ and $v$ are independent and uniform on $S^{d-1}$, then $E\langle u,v\rangle=0$ and $\operatorname{Var}\langle u,v\rangle=1/d$: by symmetry $E[u_1^2]=1/d$, and $\langle u,v\rangle$ has the distribution of $u_1$. For $d=1536$ the standard deviation is $0.0255$, so unrelated texts sit close to $90^\circ$ apart, and there is room for very many nearly orthogonal directions.

### Training
Models are trained contrastively, typically with the [[InfoNCE Loss]], using in-batch and hard negatives. **Matryoshka representation learning** sums the loss over nested prefixes $d_1<\dots<d_m$ of the vector, so a stored vector can be truncated to its first $d'$ coordinates and renormalised, $e'=e_{1:d'}/\lVert e_{1:d'}\rVert$, with modest loss of quality.

### Practical cautions
- A score is not a probability: a cosine of $0.85$ does not mean 85% relevance, and thresholds must be calibrated on validation data.
- Scores from different models are not comparable; queries and documents must be embedded with the same model, and changing the model means re-indexing everything.
- High similarity measures topical affinity, not factual truth.
- Memory is $4d$ bytes per float32 vector: $10^6$ vectors of dimension 1536 take about $6.1$ GB before index overhead.

## Examples
On $S^1$: $u=(1,0)$, $v=(1/\sqrt2,1/\sqrt2)$, $w=(0,1)$. Then $\cos(u,v)=\cos(v,w)=0.707$ ($45^\circ$) and $\cos(u,w)=0$ ($90^\circ$). Using the identity, $\lVert u-v\rVert^2=2-2(0.707)=0.586$ and $\lVert u-w\rVert^2=2$, so the distance ranking from $u$ ($v$ before $w$) matches the cosine ranking.

## See also
[[InfoNCE Loss]], [[Approximate Nearest Neighbor Search]], [[Retrieval Evaluation Metrics]], [[Transformer]], [[Distance and Similarity Measures in Data Science]], [[Dot Product]]
