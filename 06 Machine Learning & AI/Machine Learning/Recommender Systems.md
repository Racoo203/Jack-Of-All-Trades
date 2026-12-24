---
title: "Recommender Systems"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 3 - Modelacion y visualizacion"
level: BSc
status: seeding
confidence: 0
source: mixed
source_ref: "TC2004B M3 slides (Modelos de aprendizaje automatico: aprendizaje no supervisado, asociacion, ejemplo recomendaciones de compra) and M3 Activity 4 title; Agrawal and Srikant, Fast Algorithms for Mining Association Rules, VLDB (1994); Koren, Bell and Volinsky, Matrix Factorization Techniques for Recommender Systems, IEEE Computer (2009)"
tags: [data-science-analysis, recommender-systems, unsupervised-learning]
---

<!-- UNVERIFIED: in the TC2004B sources, the M3 slides name "purchase recommendations" only as the application of association (unsupervised) learning, and the M3 activity titled "regression models and recommender systems" contains only regression work. Association rules, collaborative filtering and matrix factorisation below are canonical. Check whether recommenders were covered in class. -->

## Definition
A **recommender system** ranks items (products, films, articles) for a user by predicting how much the user would like each item they have not yet seen. The data are usually a sparse **user-item matrix** $R\in\mathbb R^{m\times n}$ whose entry $r_{ui}$ is an explicit rating or an implicit signal (purchase, click), with most entries missing.

The main families:
1. **Association rules** (market-basket analysis): find items that are bought together and recommend the consequent of a rule whose antecedent is in the basket. This is the course's example of unsupervised association learning.
2. **Content-based filtering**: describe each item by features and recommend items similar to those the user liked.
3. **Collaborative filtering**: use only the user-item matrix; similar users like similar items.
4. **Hybrid** systems combine these.

## Properties
### Association rules: support, confidence, lift
For a set of transactions and itemsets $A$, $B$ with $A\cap B=\varnothing$, the rule $A\Rightarrow B$ has
$$
\text{supp}(A\Rightarrow B)=\Pr(A\cup B\ \text{in a basket}),\qquad
\text{conf}(A\Rightarrow B)=\frac{\text{supp}(A\cup B)}{\text{supp}(A)}=\widehat{\Pr}(B\mid A),\qquad
\text{lift}=\frac{\text{conf}(A\Rightarrow B)}{\text{supp}(B)} .
$$
Lift $>1$ means $A$ and $B$ co-occur more often than if they were independent; lift $=1$ is independence. A rule is kept when support and confidence exceed chosen minimums; high confidence alone can mislead when $B$ is common anyway, which is why lift is reported.

### Apriori principle
Every subset of a frequent itemset is frequent (support can only fall when items are added: $\text{supp}(A\cup\{x\})\le\text{supp}(A)$, since every basket containing $A\cup\{x\}$ contains $A$). The Apriori algorithm therefore builds frequent itemsets level by level and discards any candidate of size $k+1$ that has an infrequent subset of size $k$, which prunes the exponential search space.
<!-- ADDED: canonical, not in course sources -->

### Neighbourhood collaborative filtering
User-based: predict $r_{ui}$ from the ratings of the $k$ users most similar to $u$ who rated $i$,
$$
\hat r_{ui}=\bar r_u+\frac{\sum_{v\in N_k(u)}\operatorname{sim}(u,v)\,(r_{vi}-\bar r_v)}{\sum_{v\in N_k(u)}\lvert\operatorname{sim}(u,v)\rvert},
$$
with similarity such as cosine or Pearson correlation computed on co-rated items (see [[Distance and Similarity Measures in Data Science]], [[k-Nearest Neighbors]]). Item-based filtering does the same with item-item similarities and scales better when items are fewer and more stable than users.
<!-- ADDED: canonical, not in course sources -->

### Matrix factorisation
Approximate $r_{ui}\approx\mu+b_u+b_i+\mathbf p_u^\top\mathbf q_i$ with $d$-dimensional latent vectors, fitted only on the observed entries $\Omega$:
$$
\min_{P,Q,b}\ \sum_{(u,i)\in\Omega}\big(r_{ui}-\mu-b_u-b_i-\mathbf p_u^\top\mathbf q_i\big)^2+\lambda\Big(\sum_u\lVert\mathbf p_u\rVert^2+\sum_i\lVert\mathbf q_i\rVert^2+\sum b^2\Big),
$$
by stochastic gradient descent or alternating least squares (with $Q$ fixed, each $\mathbf p_u$ is a [[Regularization|ridge]] regression). It is related to a truncated [[Singular Value Decomposition]], which cannot be applied directly because most entries are missing. The learned item vectors are embeddings, and serving top-$k$ items is a nearest-neighbour search (see [[Approximate Nearest Neighbor Search]]).
<!-- ADDED: canonical, not in course sources -->

### Practical issues
- **Cold start**: new users or items have no interactions; content features or popularity fill the gap.
- **Sparsity and popularity bias**: a few items get most interactions.
- **Evaluation**: hold out some interactions per user and measure ranking quality (precision@$k$, recall@$k$) rather than accuracy; see [[Classification Metrics]].

## Examples
Five baskets: {bread, milk}, {bread, diapers, beer, eggs}, {milk, diapers, beer, cola}, {bread, milk, diapers, beer}, {bread, milk, diapers, cola}. For the rule {diapers} $\Rightarrow$ {beer}:
- support $=3/5=0.6$ (baskets 2, 3, 4);
- confidence $=3/4=0.75$ (diapers appear in 4 baskets);
- lift $=0.75/0.6=1.25>1$: buying diapers raises the chance of beer, so beer is recommended to diaper buyers.

## See also
[[k-Nearest Neighbors]], [[Distance and Similarity Measures in Data Science]], [[Singular Value Decomposition]], [[Approximate Nearest Neighbor Search]], [[Regularization]], [[CRISP-DM]], [[Stochastic Gradient Descent]], [[Embeddings]]
