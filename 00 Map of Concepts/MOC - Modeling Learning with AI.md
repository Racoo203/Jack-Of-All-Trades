---
subject: Modeling Learning with AI
type: MOC
course_code: TC2034
course_name_es: "Modelación del aprendizaje con inteligencia artificial"
domain: Machine Learning & AI
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - modeling-learning-with-ai
---
## Where the notes live

A five-week Tec class taught in Spanish (spring 2024), a first course in classical machine learning with scikit-learn. Its two projects applied supervised and unsupervised learning to health data sets. Notes are filed by concept:

- `06 Machine Learning & AI/Machine Learning/` (root): the four notes this class created, [[Machine Learning]], [[Supervised Learning]], [[Unsupervised Learning]] and [[Kernel Trick]]
- notes from other courses that this class extended, which keep their original course code and carry a section headed "(TC2034)": [[Decision Tree]], [[Support Vector Machine]], [[Logistic Regression]], [[Classification Metrics]], [[ROC Curve and AUC]] (TC2004B); [[Multiple Linear Regression]], [[Hierarchical Cluster Analysis]], [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]] (MA2003B)
- notes the class covered that needed no change, linked below: Random Forest, cross-validation, hyperparameter search, the train/validation/test split, bias-variance, silhouette, distances, and the RL notes in 05

New notes carry `course_code: TC2034` and the tag `modeling-learning-with-ai`.

```base
views:
  - type: table
    name: "Modeling Learning with AI notes"
    filters:
      and:
        - 'note.course_code == "TC2034"'
    groupBy:
      property: note.course_unit
      direction: ASC
    order:
      - file.name
      - note.status
```

## Concept narrative

Machine learning is the part of AI where behaviour is learned from data. Supervised learning fits a map from features to labels, a continuous label for regression and a category for classification, and judges it on data it never saw. Unsupervised learning has no labels and looks for structure. Reinforcement learning learns a policy from rewards.

The class builds supervised learning from linear models upwards. Linear regression minimises the mean squared error, and logistic regression minimises cross-entropy. Both are trained by gradient descent, which makes the learning rate the first hyperparameter. Decision trees split greedily on Gini impurity or information gain. They are easy to read but unstable and prone to overfitting, which random forests fix by bagging and feature subsampling. Support vector machines maximise the margin, with $C$ trading margin width against training errors, and the kernel trick makes them non-linear. Models are compared by the confusion-matrix metrics and the ROC curve, tuned by cross-validated grid search, and the test set is touched only once.

Unsupervised learning in the class means clustering. K-means alternates assigning points and updating means, and $k$ is chosen by the elbow or the silhouette. Hierarchical clustering builds a dendrogram, bottom-up or top-down, and the linkage decides what "distance between clusters" means. The optional last unit introduces reinforcement learning on a grid world through the Bellman equation.

## Concept map

### I. Introducción al aprendizaje automático
- [[Machine Learning]]: AI ⊃ ML ⊃ DL; supervised, unsupervised and reinforcement learning; the project lifecycle

### II. Aprendizaje supervisado
- [[Supervised Learning]]: regression versus classification; the 7-step process; the golden rule on test data; the Titanic pipeline
- [[Train-Validation-Test Split]]: train fits parameters, validation tunes, test is used once
- [[Multiple Linear Regression]]: $\hat y=\beta_0+\sum_j\beta_jx_j$; gradient descent on MSE, $\partial\text{MSE}/\partial\beta_j=-\frac2n\sum_ix_{ij}(y_i-\hat y_i)$
- [[Steepest Descent]], [[Stochastic Gradient Descent]]: the optimiser and the learning-rate effect
- [[Logistic Regression]]: $p=1/(1+e^{-z})$; odds; cross-entropy; update $\beta\leftarrow\beta-\frac{\alpha}{N}X^\top(\hat p-y)$
- [[Decision Tree]]: Gini $1-\sum_ip_i^2$, entropy $-\sum_ip_i\log_2p_i$, information gain; midpoint thresholds; regression trees
- [[Random Forest]]: bootstrap samples + random feature subsets; vote or average
- [[Bias-Variance Tradeoff]]: underfitting versus overfitting from training and validation scores
- [[Classification Metrics]]: accuracy, precision, recall, $F_1=2TP/(2TP+FP+FN)$
- [[ROC Curve and AUC]]: TPR against FPR over thresholds; AUC
- [[Support Vector Machine]]: $\max 2/\lVert w\rVert$ s.t. $y_n(w^\top x_n+b)\ge1$; soft margin with hinge loss and $C$
- [[Kernel Trick]]: $K(a,b)=\langle\phi(a),\phi(b)\rangle$; linear, polynomial, RBF, sigmoid
- [[Cross-Validation]]: $k$ folds, average the metric
- [[Hyperparameter Search]]: grid or random search with cross-validation

### III. Aprendizaje no supervisado
- [[Unsupervised Learning]]: five task types; the clustering process; partitioning / density / hierarchical
- [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]]: assign, update, repeat; elbow on inertia; weaknesses
- [[Distance and Similarity Measures in Data Science]]: Euclidean, Manhattan, Chebyshev, Hamming
- [[Clustering Evaluation Metrics]]: silhouette $s=(b-a)/\max(a,b)$
- [[Hierarchical Cluster Analysis]]: agglomerative and divisive; single, complete, average, centroid and Ward linkage; dendrograms
- [[Single Linkage Clustering and Dendrograms]]: the TDA view of single linkage

### IV. Aprendizaje por refuerzo (opcional)
- Grid-world deck (after Serrano.Academy): states and values, the [[Bellman equation]] with a step [[Reward function|reward]] and a [[Discount factor]], the resulting policy ([[Deterministic & Stochastic policies]]); value and policy networks in [[Deep Reinforcement Learning]]. No note was edited for this unit (Raúl's decision, 2026-12-20).

## Key dependency chains

```
Machine Learning -> Supervised Learning -> Train-Validation-Test Split -> Cross-Validation -> Hyperparameter Search
Steepest Descent -> Multiple Linear Regression (MSE) -> Logistic Regression (cross-entropy)
Shannon entropy -> Decision Tree (Gini / information gain) -> Random Forest (bagging)
Inner Product Space -> Kernel Trick -> Support Vector Machine (margin, hinge loss, C)
Confusion matrix -> Classification Metrics -> ROC Curve and AUC
Machine Learning -> Unsupervised Learning -> K-Means (elbow, silhouette) ; -> Hierarchical Cluster Analysis (linkage, dendrogram)
Markov Decision Process -> Bellman equation -> policy (unit IV)
```

## Exam focus

The final exam (E3) listed: ML and its paradigms; train, validation and test sets; linear and logistic regression; decision trees and random forests; SVM; k-means and hierarchical clustering; cross-validation and hyperparameter search; the confusion matrix and its metrics; the ROC curve and AUC. Typical questions:

- Compute Gini, entropy and information gain for a small table, including the midpoint thresholds of a numeric feature (Actividad 3 asked for all three on a 15-row table).
- Write one gradient-descent update for linear or logistic regression.
- Compute accuracy, precision, recall and $F_1$ from a confusion matrix; read an ROC curve and compare AUCs.
- Explain what $C$ and the kernel do in an SVM.
- Run k-means or single/complete linkage by hand on a small distance matrix; choose $k$ by the elbow or the silhouette.
- Projects: a full supervised pipeline (E1) and a clustering pipeline (E2) on a health data set, each comparing a class method with a researched one.

## Glossary (ES → EN)

| Español | English note |
|---|---|
| Aprendizaje automático | [[Machine Learning]] |
| Aprendizaje supervisado; regresión, clasificación | [[Supervised Learning]] |
| Aprendizaje no supervisado; agrupamiento | [[Unsupervised Learning]] |
| Conjuntos de entrenamiento, validación y prueba | [[Train-Validation-Test Split]] |
| Regresión lineal; gradiente descendente; razón (tasa) de aprendizaje | [[Multiple Linear Regression]] |
| Regresión logística; momios | [[Logistic Regression]] |
| Árbol de decisión; índice Gini; entropía; ganancia de información | [[Decision Tree]] |
| Bosque aleatorio; muestreo con reemplazo | [[Random Forest]] |
| Subajuste, sobreajuste | [[Bias-Variance Tradeoff]] |
| Matriz de confusión; exactitud, precisión, exhaustividad (recall) | [[Classification Metrics]] |
| Curva ROC; área bajo la curva | [[ROC Curve and AUC]] |
| Máquina de vectores de soporte; clasificador de margen máximo; hiperplano | [[Support Vector Machine]] |
| Truco del kernel; funciones de kernel | [[Kernel Trick]] |
| Validación cruzada | [[Cross-Validation]] |
| Ajuste de hiperparámetros | [[Hyperparameter Search]] |
| K-medias; método del codo; inercia | [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]] |
| Coeficiente de silueta | [[Clustering Evaluation Metrics]] |
| Clustering jerárquico; aglomerativo, divisivo; dendrograma; enlace (linkage) | [[Hierarchical Cluster Analysis]] |
| Distancia euclidiana, Manhattan, Chebyshev, Hamming | [[Distance and Similarity Measures in Data Science]] |
| Aprendizaje por refuerzo; ecuación de Bellman; política | [[Bellman equation]] |

## Open questions

- [ ] Slide errors flagged in the notes (no vault note was wrong): the SVM deck says SVM "uses linear regression" and puts support vectors "on the hyperplane", and dates SVM to the early 1980s ([[Support Vector Machine]]); the logistic-regression slide 23 has a wrong exponent sign, a missing minus and a spurious factor 2 ([[Logistic Regression]]); "F1 is a geometric mean" ([[Classification Metrics]]); "AUC lies between 0.5 and 1" ([[ROC Curve and AUC]]); the Ward slide's "smallest merged SSE" ([[Hierarchical Cluster Analysis]]).
- [ ] Association rules (support, confidence, lift, Apriori) are named in the unsupervised deck but were not taught. They have no note yet.
- [ ] Not ingested: the video links in the `_Links` file and inside the decks, the pandas refresher on video-game sales (tool practice), and the CSV data sets.
