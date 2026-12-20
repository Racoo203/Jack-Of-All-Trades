---
title: "Support Vector Machine"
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
source_ref: "TC2004B M3 slides (Class4 Classifiers: SVM), notebook SVClassifier (wine type), M4 notebook NNs (GridSearchCV over SVC); Cortes and Vapnik (1995); scikit-learn SVM guide; TC2034 deck 04 Máquinas de Vectores de Soporte (after Serrano.Academy and StatQuest), notebook AprendizajeSupervisado (Titanic SVC grid search); Vapnik and Chervonenkis (1963); Boser, Guyon and Vapnik (1992)"
tags: [data-science-analysis, classification, kernel-methods]
---

## Definition
A **support vector machine (SVM)** classifier with labels $y_i\in\{-1,+1\}$ finds the hyperplane $w^\top x+b=0$ that separates the classes with the largest **margin**. The margin is the distance from the hyperplane to the nearest training points, the **support vectors**. For separable data (hard margin):
$$
\min_{w,b}\ \tfrac12\lVert w\rVert^2\quad\text{s.t.}\quad y_i(w^\top x_i+b)\ge1\ \ \forall i .
$$
For overlapping classes (**soft margin**), slack variables $\xi_i\ge0$ allow violations at a price $C$:
$$
\min_{w,b,\xi}\ \tfrac12\lVert w\rVert^2+C\sum_i\xi_i\quad\text{s.t.}\quad y_i(w^\top x_i+b)\ge1-\xi_i .
$$
A new point is classified by $\operatorname{sign}(w^\top x+b)$. scikit-learn's classifier is `SVC`, and `SVR` handles regression.

## Properties
### Why the margin is $2/\lVert w\rVert$
The distance from a point $x$ to the hyperplane is $\lvert w^\top x+b\rvert/\lVert w\rVert$. The constraints put the closest points of each class at $w^\top x+b=\pm1$, so each side of the margin has width $1/\lVert w\rVert$ and the total is $2/\lVert w\rVert$. Maximising the margin is therefore minimising $\lVert w\rVert^2$, a convex quadratic program (see [[Lagrange Multipliers]]).

### Support vectors and the dual
The solution depends only on the points with active constraints: those on the margin, or with $\xi_i>0$. In the dual problem
$$
w=\sum_i\alpha_iy_ix_i,\qquad 0\le\alpha_i\le C,
$$
and the data enter only through inner products $x_i^\top x_j$.

### Kernels
Replacing $x_i^\top x_j$ by a kernel $K(x_i,x_j)$ fits a linear separator in an implicit feature space, which gives a non-linear boundary in the original space (the kernel trick):
- linear: $x^\top x'$;
- polynomial: $(\gamma\,x^\top x'+r)^d$;
- RBF (Gaussian, the default): $\exp(-\gamma\lVert x-x'\rVert^2)$;
- sigmoid: $\tanh(\gamma\,x^\top x'+r)$, a valid kernel only for some parameter values.

Why this works, which functions qualify (Mercer's condition) and the course's $x\mapsto(x,x^2)$ example are in [[Kernel Trick]].

### What $C$ and $\gamma$ do
**Large $C$** penalises violations heavily: a narrow margin that fits the training data closely, with low bias, high variance and a risk of overfitting. **Small $C$** gives a wide margin and more regularisation. A larger RBF $\gamma$ makes each point's influence more local, which also gives a wigglier boundary. Both are tuned jointly by [[Hyperparameter Search]] on a log grid.

> [!warning] Course notebook comment
> The SVClassifier notebook comments `C` as "Higher = more noise = less overfitting". The effect is the opposite: $C$ is the inverse of the regularisation strength, so a higher $C$ means less regularisation and more risk of overfitting.

### Soft margin as hinge-loss minimisation (TC2034)
At the optimum of the soft-margin problem each slack equals $\xi_i=\max\{0,\,1-y_i(w^\top x_i+b)\}$: zero for points outside the margin, positive for points inside it or misclassified. Substituting removes the constraints:
$$
\min_{w,b}\ \underbrace{\tfrac12\lVert w\rVert^2}_{\text{margin (regulariser)}}+C\sum_{i=1}^n\underbrace{\max\{0,\,1-y_i(w^\top x_i+b)\}}_{\text{hinge loss}} .
$$
The course reads this as "$C$ times the classification error plus the margin error". A small $C$ cares mostly about a wide margin, and a large $C$ mostly about classifying the training points correctly. The objective is convex but not differentiable at the hinge, so it is minimised by subgradient descent:
<!-- ADDED: canonical, not in source notes -->
$$
\partial_w=w-C\sum_{i\in V}y_ix_i,\qquad \partial_b=-C\sum_{i\in V}y_i,\qquad V=\{i:\ y_i(w^\top x_i+b)<1\},
$$
and $w\leftarrow w-\eta\,\partial_w$, $b\leftarrow b-\eta\,\partial_b$. Only the points in $V$ (inside the margin or misclassified) pull on the boundary, which is the support-vector property again. The hinge loss is also listed in [[Loss Functions (Neural Networks)]].

### The "SVM trick" (TC2034)
The course's intuition algorithm (after Serrano.Academy) keeps a line and two parallel margin lines:
1. Start with a random line and two equidistant parallel lines.
2. Choose a number of epochs (1000) and an expansion factor close to 1 (0.99).
3. Repeat: pick a random training point. If it is correctly classified, do nothing. If not, move the line towards it, as the [[Perceptron]] does. Then widen the margin by multiplying $w$ and $b$ by the expansion factor, which divides $\lVert w\rVert$ and so increases $2/\lVert w\rVert$.

<!-- ADDED: canonical, not in source notes -->
This is stochastic subgradient descent on the hinge-loss objective above, one point at a time: the shrinking of $w$ is the step on $\tfrac12\lVert w\rVert^2$, and the move towards a point is the step on its hinge term. It conveys the trade-off, but it is a heuristic. Libraries solve the dual quadratic program instead (libsvm's SMO in scikit-learn's `SVC`).

> [!warning] Course deck, slide 2
> The slide says SVM "uses linear regression to find the line with the smallest error" and that the support vectors "lie on the hyperplane". SVM solves the margin-maximising quadratic program above, not a regression. The support vectors lie on the margin hyperplanes $w^\top x+b=\pm1$, or inside the margin when they have slack, not on the decision hyperplane $w^\top x+b=0$. The slide also dates SVM to the early 1980s. The maximal-margin idea is Vapnik and Chervonenkis (1963), kernel SVMs are Boser, Guyon and Vapnik (1992), and the soft margin is Cortes and Vapnik (1995).

### Practicalities
SVMs need [[Data Scaling and Standardization|scaled features]], because the RBF kernel and the margin depend on distances. Training is roughly $O(n^2)$ to $O(n^3)$, which is slow for very large $n$. Plain SVMs do not output probabilities; `probability=True` adds Platt scaling. `class_weight` handles imbalance.

## Examples
Two points, $(1,1)$ with $y=-1$ and $(3,3)$ with $y=+1$. The maximum-margin hyperplane is $x_1+x_2=4$, with $w=(0.5,0.5)$ and $b=-2$. Check: $(3,3)$ gives $3-2=1$, and $(1,1)$ gives $-(1-2)=1$, so both lie on the margin and both are support vectors. The margin is $2/\lVert w\rVert=2/0.707=2.83$, the distance between the points.

In the course notebooks, a degree-2 polynomial SVC classifies wine type, and `GridSearchCV` with 5-fold CV and `scoring="f1_macro"` searches 81 combinations of `C`, `kernel`, `degree` and `gamma` (405 fits).

In the TC2034 Titanic notebook, an SVM is scored with 10-fold cross-validation and then grid-searched (5-fold, the `GridSearchCV` default) over $C\in\{0.01,0.1,1,10,50\}$ and the linear, polynomial, RBF and sigmoid kernels, alongside logistic regression and a random forest. The forest won on AUC (see [[Supervised Learning]]).

## See also
[[Kernel Trick]], [[Logistic Regression]], [[k-Nearest Neighbors]], [[Hyperparameter Search]], [[Imbalanced Data Resampling]], [[Lagrange Multipliers]], [[Regularization]]
