---
title: "Supervised Learning"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2034"
course_name: "Modeling Learning with AI"
course_unit: "II. Aprendizaje supervisado"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2034 deck 02 Aprendizaje Supervisado (modelos lineales); notebook AprendizajeSupervisado (Titanic); Hastie, Tibshirani and Friedman, ESL (2e) ch. 2"
tags: [modeling-learning-with-ai, machine-learning, supervised-learning]
---

## Definition
**Supervised learning** fits a function $f$ from a labelled data set $\{(x_i,y_i)\}_{i=1}^n$, where $x_i$ are the **features** (independent variables) and $y_i$ the **labels** (dependent or output variable). Training adjusts the model's parameters $\theta$ to minimise the discrepancy between predictions and labels on the training set,
$$
\hat\theta=\arg\min_\theta\ \frac1n\sum_{i=1}^n L\big(y_i,f_\theta(x_i)\big),
$$
for a loss $L$, and the fitted $f_{\hat\theta}$ then predicts labels of new inputs.

## Properties
### Regression versus classification
- **Regression**: $y$ is continuous. Example from the course: predict a student's project grade from experience and the grade on assignment 3. Losses: squared or absolute error. Models: [[Multiple Linear Regression]], regression trees, [[Random Forest]].
- **Classification**: $y$ is a category. The same inputs, but predict whether the student gets an A+ or not. Losses: [[Cross-Entropy Loss]], hinge. Models: [[Logistic Regression]], [[Decision Tree]], [[Support Vector Machine]], [[k-Nearest Neighbors]], [[Naive Bayes Classifier]].

### The supervised workflow
The course's seven steps:
1. Collect data.
2. Prepare it ([[Missing Data Handling]], [[Categorical Encoding]], [[Data Scaling and Standardization]]).
3. Choose an algorithm.
4. Fit a model.
5. Choose a validation method ([[Train-Validation-Test Split]], [[Cross-Validation]]).
6. Examine the fit and update it until satisfied ([[Hyperparameter Search]]).
7. Use the fitted model to predict.

### Three data sets and the golden rule
The data are split into a **training** set (fit the parameters), a **validation** set (tune hyperparameters and choose between models) and a **test** set (estimate final performance once). The course's golden rule: *the test data must not influence the training phase in any way*. Any decision taken after looking at test performance (a feature, a hyperparameter, a model choice) turns the test set into a validation set, and the reported score becomes optimistically biased. The same holds for preprocessing: scalers and imputers are fitted on the training data only.

### Generalisation
The goal is low error on new data, not on the training data. Training error falls as the model gets more flexible, but error on new data falls and then rises again: underfitting on one side, overfitting on the other (see [[Bias-Variance Tradeoff]]). Validation scores, not training scores, are what choose the model.

## Examples
**Titanic survival (course notebook, paraphrased).** 891 passengers, target `Survived`.
1. Drop identifier-like columns (`PassengerId`, `Name`, `Ticket`, `Cabin`).
2. Impute missing ages with a central value (28, the median).
3. Replace `SibSp` and `Parch` with an engineered `Alone` flag ([[Feature Engineering]]).
4. One-hot encode `Sex` and `Embarked`.
5. Scale with a robust scaler.
6. Split 80/20 into training and test.
7. For logistic regression, a random forest and an SVM: score with 10-fold cross-validation, then grid-search the hyperparameters.
8. Evaluate the best of each on the test set with a confusion matrix and the [[ROC Curve and AUC]].

The random forest won, with AUC 0.88. In this notebook, as in many tutorials, the scaler was fitted on all rows before the split. Strictly, it should be fitted on the training rows only, to respect the golden rule.

## See also
[[Machine Learning]], [[Unsupervised Learning]], [[Train-Validation-Test Split]], [[Cross-Validation]], [[Classification Metrics]], [[Bias-Variance Tradeoff]]
