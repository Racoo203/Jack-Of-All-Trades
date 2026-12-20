---
title: "Decision Tree"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 3 - Modelacion y visualizacion"
unit: "Classification"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B M3 slides (Clasificadores: arboles de decision; Modelos de aprendizaje: arboles de decision, loan example after Liu, Web Data Mining), notebook DTClassifiers (Seattle weather), M4 reading (Berkeley CS194-10 lecture 8); Quinlan (1986); Breiman et al., CART (1984)"
tags: [data-science-analysis, classification, decision-trees]
---

## Definition
A **decision tree** predicts by asking a sequence of questions about the features. Each internal node tests one feature (a category, or $x_j\le c$ for a numerical feature), each branch is an outcome of the test, and each leaf holds a prediction:
- for **classification**, the majority class of the training points in the leaf (or the class proportions);
- for **regression**, the mean of the training targets in the leaf.

Each root-to-leaf path is a rule, "IF ... AND ... THEN class", so a tree is a white-box model.

The tree is grown greedily, top-down. At each node:
1. Evaluate every candidate split of every feature with an **impurity** measure.
2. Choose the split with the largest decrease in impurity.
3. Partition the data and recurse on each child.
4. Stop when a node is pure, no split improves impurity, or a size or depth limit is reached.

Finding the optimal tree is NP-hard, which is why every practical algorithm is a greedy heuristic.

## Properties
### Impurity measures
For a node $D$ with class proportions $p_1,\dots,p_K$:
$$
\text{Entropy}(D)=-\sum_k p_k\log_2 p_k,\qquad \text{Gini}(D)=1-\sum_k p_k^2 .
$$
Both are $0$ for a pure node and largest when the classes are equally mixed: entropy $1$ bit and Gini $0.5$ for two equal classes. Entropy is the [[Shannon entropy]] of the class distribution.

### Information gain and gain ratio
Splitting $D$ by attribute $A$ into subsets $D_1,\dots,D_v$:
$$
\text{entropy}_A(D)=\sum_{j=1}^{v}\frac{\lvert D_j\rvert}{\lvert D\rvert}\,\text{entropy}(D_j),\qquad \text{gain}(D,A)=\text{entropy}(D)-\text{entropy}_A(D).
$$
Information gain favours attributes with many values; an ID column has maximal gain and no use. C4.5 corrects this with the **gain ratio** $\text{gain}/\text{SplitInfo}$, where $\text{SplitInfo}=-\sum_j\frac{\lvert D_j\rvert}{\lvert D\rvert}\log_2\frac{\lvert D_j\rvert}{\lvert D\rvert}$.

### Algorithms
- **ID3** (Quinlan, 1986): categorical features, information gain, one branch per value.
- **C4.5 / C5.0**: gain ratio, numerical thresholds, missing values, post-pruning.
- **CART**: binary splits, Gini for classification and variance (MSE) reduction for regression, cost-complexity pruning. scikit-learn implements an optimised CART.

### Numerical features
Sort the values $v_1<\cdots<v_r$, try thresholds between adjacent values, and keep the best. A numerical feature can be split again further down the tree.

### Overfitting and pruning
A tree can always fit the training set perfectly: in the extreme, one leaf per point. That memorises noise. The remedies:
- **Pre-pruning** (early stopping): `max_depth`, `min_samples_split`, `min_samples_leaf`, `min_impurity_decrease`.
- **Post-pruning**: grow a full tree, then cut subtrees back. Cost-complexity pruning minimises $R_\alpha(T)=R(T)+\alpha\,\lvert\text{leaves}(T)\rvert$ (`ccp_alpha`), with $\alpha$ chosen by [[Cross-Validation]].

See [[Bias-Variance Tradeoff]]: deep trees have low bias and high variance, which [[Random Forest|random forests]] reduce by averaging.

### Feature importance
The importance of a feature is the total impurity decrease from all the splits on it, weighted by the fraction of samples reaching each split and normalised to sum to $1$ (`feature_importances_`). It is biased towards high-cardinality features; permutation importance is a more reliable check.

### Strengths and weaknesses
Trees are interpretable, need no scaling, handle mixed feature types and capture interactions. They are unstable (a small change in the data can change the whole tree), their decision boundaries are axis-parallel, and on their own they are usually less accurate than ensembles.

## Examples
**Loan approval (course exercise, 15 applicants: 9 yes, 6 no).** $\text{entropy}(D)=-\tfrac9{15}\log_2\tfrac9{15}-\tfrac6{15}\log_2\tfrac6{15}=0.971$.
- *Age*: young (2 yes, 3 no), middle (3, 2) and old (4, 1), with entropies $0.971$, $0.971$ and $0.722$. So $\text{entropy}_{Age}=\tfrac5{15}(0.971+0.971+0.722)=0.888$ and the gain is $0.083$.
- *Own house*: true (6 yes, 0 no, entropy $0$) and false (3 yes, 6 no, entropy $0.918$). So $\text{entropy}_{Own}=\tfrac9{15}\cdot0.918=0.551$ and the gain is $0.420$.

*Own house* becomes the root. Its "true" branch is a pure leaf (approve). With Gini the choice is the same: the root has Gini $0.48$, and after the split the impurity is $\tfrac9{15}\cdot0.444=0.267$.

**Course notebook (Seattle weather type).** An unrestricted entropy tree scored $0.744$ test accuracy. A balanced tree with `max_depth=4` scored $0.754$, the same or better with far fewer leaves. Over-pruning with `ccp_alpha=0.025` collapsed it to $0.413$. Too little pruning overfits and too much underfits.

## See also
[[Random Forest]], [[Shannon entropy]], [[Bias-Variance Tradeoff]], [[Classification Metrics]], [[Feature Engineering]], [[Regularization]]
