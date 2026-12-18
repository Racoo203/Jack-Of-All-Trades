---
title: "Retrieval Evaluation Metrics"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Taller Text Embeddings"
unit: "Search Algorithms"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): text-embeddings slides; Jarvelin and Kekalainen, nDCG (2002)"
tags: [data-structures-algorithms, models-tda, information-retrieval]
---

## Definition
Retrieval metrics score a ranked search system against a labelled test set: a set of queries $Q$ and, for each query $q$, the set $\mathcal R_q$ of relevant documents. Let $\mathcal T_q^{(k)}$ be the top $k$ results returned.
$$
\begin{aligned}
\mathrm{Recall@}k&=\frac1{\lvert Q\rvert}\sum_{q\in Q}\frac{\lvert\mathcal R_q\cap\mathcal T_q^{(k)}\rvert}{\lvert\mathcal R_q\rvert}, &
\mathrm{Hit@}k&=\frac1{\lvert Q\rvert}\sum_{q\in Q}\mathbb 1\big(\mathcal R_q\cap\mathcal T_q^{(k)}\neq\varnothing\big),\\
\mathrm{MRR}&=\frac1{\lvert Q\rvert}\sum_{q\in Q}\frac1{\operatorname{rank}_q}, &
\mathrm{nDCG@}k&=\frac{\mathrm{DCG@}k}{\mathrm{IDCG@}k},\quad \mathrm{DCG@}k=\sum_{i=1}^{k}\frac{\mathrm{rel}_i}{\log_2(i+1)},
\end{aligned}
$$
where $\operatorname{rank}_q$ is the position of the first relevant result (the term is 0 if none is returned), $\mathrm{rel}_i$ is the graded relevance of the result at position $i$, and IDCG is the DCG of the ideal ordering.

## Properties
### What each one measures
- **Recall@$k$**: the share of the relevant material found in the first $k$ results. In retrieval-augmented generation it says whether the context passed to the model contains the needed facts.
- **Hit@$k$**: whether anything relevant appears at all; it ignores how many.
- **MRR**: how high the first relevant result is ranked; the penalty is hyperbolic (rank 1 gives 1, rank 2 gives 0.5, rank 5 gives 0.2). Suited to question answering and FAQ search, where one good answer is enough.
- **nDCG@$k$**: uses graded relevance and discounts by position logarithmically; normalising by IDCG puts it in $[0,1]$ and makes queries comparable.

### Two kinds of "metric"
Cosine similarity or distance ([[Embeddings]]) scores single pairs of vectors at query time; the metrics here evaluate the whole system offline. They answer different questions and should not be confused.

### Test-set hygiene
Build 30-100 realistic queries with their relevant document IDs, from user logs, expert judgement, or LLM-generated questions checked by a person. Keep the set held out: tuning chunk sizes or fine-tuning on it gives optimistic scores, the same leakage issue as in [[Time Series Cross-Validation]].

## Examples
Three queries with $k=3$: $q_1$ has relevant $\{a,b\}$ and returns $(a,x,b,\dots)$; $q_2$ has relevant $\{c\}$ and returns $(x,y,c,\dots)$; $q_3$ has relevant $\{d\}$ and $d$ is not returned. Recall@3 $=(1+1+0)/3=0.667$, Hit@3 $=0.667$, MRR $=(1+\tfrac13+0)/3=0.444$. For $q_1$ with binary relevance, $\mathrm{DCG@3}=1+\tfrac1{\log_2 4}=1.5$ and the ideal ordering gives $1+\tfrac1{\log_2 3}=1.631$, so nDCG@3 $=0.920$.

## See also
[[Embeddings]], [[Approximate Nearest Neighbor Search]], [[InfoNCE Loss]], [[Forecast Accuracy Measures]]
