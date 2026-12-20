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
source_ref: "TC2004B M3 slides (Class4 Classifiers: SVM), notebook SVClassifier (wine type), M4 notebook NNs (GridSearchCV over SVC); Cortes and Vapnik (1995); scikit-learn SVM guide"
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
- RBF (Gaussian, the default): $\exp(-\gamma\lVert x-x'\rVert^2)$.

### What $C$ and $\gamma$ do
**Large $C$** penalises violations heavily: a narrow margin that fits the training data closely, with low bias, high variance and a risk of overfitting. **Small $C$** gives a wide margin and more regularisation. A larger RBF $\gamma$ makes each point's influence more local, which also gives a wigglier boundary. Both are tuned jointly by [[Hyperparameter Search]] on a log grid.

> [!warning] Course notebook comment
> The SVClassifier notebook comments `C` as "Higher = more noise = less overfitting". The effect is the opposite: $C$ is the inverse of the regularisation strength, so a higher $C$ means less regularisation and more risk of overfitting.

### Practicalities
SVMs need [[Data Scaling and Standardization|scaled features]], because the RBF kernel and the margin depend on distances. Training is roughly $O(n^2)$ to $O(n^3)$, which is slow for very large $n$. Plain SVMs do not output probabilities; `probability=True` adds Platt scaling. `class_weight` handles imbalance.

## Examples
Two points, $(1,1)$ with $y=-1$ and $(3,3)$ with $y=+1$. The maximum-margin hyperplane is $x_1+x_2=4$, with $w=(0.5,0.5)$ and $b=-2$. Check: $(3,3)$ gives $3-2=1$, and $(1,1)$ gives $-(1-2)=1$, so both lie on the margin and both are support vectors. The margin is $2/\lVert w\rVert=2/0.707=2.83$, the distance between the points.

In the course notebooks, a degree-2 polynomial SVC classifies wine type, and `GridSearchCV` with 5-fold CV and `scoring="f1_macro"` searches 81 combinations of `C`, `kernel`, `degree` and `gamma` (405 fits).

## See also
[[Logistic Regression]], [[k-Nearest Neighbors]], [[Hyperparameter Search]], [[Imbalanced Data Resampling]], [[Lagrange Multipliers]], [[Regularization]]
