---
title: "Machine Learning"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2034"
course_name: "Modeling Learning with AI"
course_unit: "I. Introducción al aprendizaje automático"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2034 deck 01 Introducción; Mitchell, Machine Learning (1997) ch. 1; Russell and Norvig, AIMA (4e) ch. 19"
tags: [modeling-learning-with-ai, machine-learning]
---

## Definition
**Machine learning (ML)** is the part of artificial intelligence that builds systems which improve at a task from data and experience, without being explicitly programmed for each case. The course stresses three aspects: the system learns automatically, it depends on data, and the work centres on algorithms and models that improve with experience.

<!-- ADDED: canonical, not in source notes -->
Mitchell's operational form: a program **learns** from experience $E$ with respect to a class of tasks $T$ and a performance measure $P$ if its performance at $T$, measured by $P$, improves with $E$.

## Properties
### AI, ML and deep learning
The three are nested: **[[Artificial Intelligence|artificial intelligence]]** is the study of agents that perceive an environment through sensors and act on it through actuators (see [[Agent-environment Interface]]). **Machine learning** is the part of AI where that behaviour is learned from data. **Deep learning** is the part of ML that uses [[Neural Networks]] with many layers. The course's milestones for AI are Deep Blue beating Kasparov (May 1997), Watson winning *Jeopardy!* (February 2011) and AlphaGo beating Lee Sedol (March 2016).

### The three paradigms
| Paradigm | Data | Goal | Typical models |
|---|---|---|---|
| [[Supervised Learning]] | inputs with labels | predict the label of new inputs | [[Multiple Linear Regression]], [[Logistic Regression]], [[Decision Tree]], [[Random Forest]], [[Support Vector Machine]], [[Neural Networks]] |
| [[Unsupervised Learning]] | inputs only | find structure: groups, low-dimensional form, anomalies | [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]], [[Hierarchical Cluster Analysis]], [[Principal Component Analysis]], [[Autoencoder]] |
| Reinforcement learning | rewards from acting in an environment; the agent creates its data as it moves | a policy that maximises the expected discounted return | [[Markov Decision Process]], [[Bellman equation]], [[Q-learning]], [[Deep Reinforcement Learning]] |

The intro deck also places evolutionary algorithms beside reinforcement learning, as learning by trial and selection.

### Task types
- **Regression**: a continuous target (a house price, a grade).
- **Classification**: a discrete target (spam or not, pass or fail).
- **Clustering, dimension reduction, association, anomaly detection, generation**: the unsupervised tasks (see [[Unsupervised Learning]]).
- **Control and decision making**: sequential decisions under reward (reinforcement learning).

### The project lifecycle
A machine-learning project runs roughly as: define the problem → collect data → clean and explore it ([[Missing Data Handling]], [[Exploratory Data Analysis]]) → engineer and select features ([[Feature Engineering]], [[Feature Selection]]) → choose and train models → evaluate on held-out data ([[Train-Validation-Test Split]], [[Cross-Validation]]) → tune ([[Hyperparameter Search]]) → deploy and monitor. [[CRISP-DM]] is the standard named version of this loop. Every model choice is a point on the [[Bias-Variance Tradeoff]].

### Why deep learning took over
Classical models plateau as data grows, while large neural networks keep improving with more data and compute. Large labelled data sets, GPUs and better training methods together made deep learning the default for images, audio and text. For tabular data of moderate size, the classical models in this course often still win.

## Examples
A spam filter: the task $T$ is labelling e-mails, the experience $E$ is a set of e-mails already labelled spam or not spam, and the performance $P$ is the fraction labelled correctly. This is supervised classification. Grouping the same e-mails into topics without labels would be unsupervised clustering. A program that learns which e-mails to show first from user clicks would be reinforcement learning.

## See also
[[Supervised Learning]], [[Unsupervised Learning]], [[Neural Networks]], [[Bias-Variance Tradeoff]], [[CRISP-DM]], [[Markov Decision Process]]
