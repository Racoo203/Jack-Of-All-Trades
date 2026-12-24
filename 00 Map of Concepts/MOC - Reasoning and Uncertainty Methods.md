---
subject: Reasoning and Uncertainty Methods
type: MOC
course_code: MA2014
course_name_es: "Análisis de métodos de razonamiento e incertidumbre"
domain: Machine Learning & AI
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - reasoning-uncertainty
---
## Concept narrative
An agent rarely knows its world completely, yet it has to act. This course builds the probabilistic toolkit for that situation, following the four units of Russell & Norvig's *Artificial Intelligence: A Modern Approach* (Part IV). The course's motivating problem is reducing deaths from accidents and misdiagnoses by reasoning from incomplete evidence: a driver reading gauges, or a doctor reading symptoms.

1. **Uncertainty.** Beliefs are probabilities. The [[Joint distribution]] answers every query by enumeration but grows as $d^n$. [[Conditional Independence]] is what makes it tractable, and the [[Naive Bayes Classifier]] is the simplest model built on it (PBL 1: a spam filter on a [[Bag-of-Words Model]]).
2. **Probabilistic reasoning.** A [[Bayesian Network]] encodes conditional independences in a DAG, so the joint factorises into local CPTs. [[D-separation]] reads independences off the graph. Queries are answered exactly by [[Variable Elimination]]; sampling methods ([[Approximate Inference in Bayesian Networks]], not taught) approximate them. PBL 2 learns a network from discretised health data.
3. **Probabilistic reasoning over time.** A [[Hidden Markov Model]] is a Bayesian network unrolled in time. The [[Forward Algorithm]] filters, the [[Forward-Backward Algorithm]] smooths, and the [[Viterbi Algorithm]] finds the most likely path. PBL 3 localises a robot in a grid from noisy wall sensors.
4. **Decision making.** A rational agent maximises [[Expected utility]]. A [[Utility function]] turns preferences into numbers, a [[Decision Network]] adds decision and utility nodes to a Bayesian network, and the [[Expected Value of Perfect Information]] says which observation is worth paying for (PBL 4).

The welcome page also frames agents as systems of beliefs, desires and intentions; that belongs to the Intelligent Agents course ([[MOC - Intelligent Agents]]).

## Concept map
<!-- UNVERIFIED: the assignment of concepts to Módulo 1-4 is inferred from the four PBL specs and the order of the "Contenidos conceptuales"; no slides were downloaded. -->

### Módulo 1 - Incertidumbre
- [[Joint distribution]]: $P(X\mid e)=\alpha\sum_y P(X,e,y)$; the full table has $d^n$ entries.
- [[Conditional Independence]]: $P(X,Y\mid Z)=P(X\mid Z)P(Y\mid Z)$; neither implies nor is implied by independence.
- [[Bayes' theorem]]: diagnostic from causal, $P(\text{cause}\mid\text{effect})=P(\text{effect}\mid\text{cause})P(\text{cause})/P(\text{effect})$.
- [[Bag-of-Words Model]]: a document becomes a vector of word counts over a vocabulary.
- [[Naive Bayes Classifier]]: $\hat c=\arg\max_c \log P(c)+\sum_j x_j\log P(w_j\mid c)$ (PBL 1).

### Módulo 2 - Razonamiento probabilístico
- [[Bayesian Network]]: $P(x_1,\dots,x_n)=\prod_i P(x_i\mid \text{parents}(X_i))$; CPTs learned by counting (PBL 2).
- [[D-separation]]: chains and forks are blocked by observing the middle node; colliders are opened by it (explaining away).
- [[Variable Elimination]]: sum out hidden variables factor by factor; linear on polytrees, NP-hard in general.

### Módulo 3 - Razonamiento probabilístico a lo largo del tiempo
- [[Hidden Markov Model]]: transition matrix $T$, diagonal sensor matrices $O_t$; robot localisation (PBL 3).
- [[Forward Algorithm]]: $f_{1:t+1}=\alpha\,O_{t+1}T^{\top}f_{1:t}$.
- [[Forward-Backward Algorithm]]: $P(X_k\mid e_{1:t})=\alpha\,f_{1:k}\times b_{k+1:t}$, $b_{k+1:t}=T\,O_{k+1}\,b_{k+2:t}$.
- [[Viterbi Algorithm]]: max-product recursion with back-pointers.

### Módulo 4 - Toma de decisiones
- [[Utility function]]: $U$ is unique up to $aU+b$, $a>0$.
- [[Expected utility]]: $EU(a\mid e)=\sum_s P(s\mid a,e)U(s)$; the MEU principle and the von Neumann-Morgenstern theorem.
- [[Decision Network]]: chance, decision and utility nodes; evaluate by trying each action (PBL 4).
- [[Expected Value of Perfect Information]]: $VPI_e(E_j)=\sum_k P(e_{jk}\mid e)\,EU(\alpha_{e_{jk}}\mid e,e_{jk})-EU(\alpha\mid e)\ge 0$.
- [[Decision Making Under Risk]]: the expected-monetary-value special case.

### Beyond the course (general knowledge, not taught in MA2014)
- [[Approximate Inference in Bayesian Networks]]: rejection sampling, likelihood weighting, Gibbs sampling.
- [[Kalman Filter]]: the Forward Algorithm for linear-Gaussian models.
- [[Partially Observable Markov Decision Process]]: decisions over time when the state is hidden; the belief is updated by filtering.
- Sequential decisions in fully observable worlds: [[Markov Decision Process]], [[Bellman equation]], [[Value Iteration Equation]].

## Key dependency chains
```
Conditional Probability -> Bayes' theorem -> Naive Bayes Classifier <- Bag-of-Words Model
Joint distribution -> Conditional Independence -> Bayesian Network -> D-separation
                                                         |-> Variable Elimination
                                                         |-> Approximate Inference in Bayesian Networks
Markov Property + Bayesian Network -> Hidden Markov Model -> Forward Algorithm -> Forward-Backward Algorithm
                                                                 |                -> Viterbi Algorithm
                                                                 |-> Kalman Filter (continuous states)
Utility function -> Expected utility -> Decision Network -> Expected Value of Perfect Information
Hidden Markov Model + Markov Decision Process -> Partially Observable Markov Decision Process
```

## Exam focus
The graded parts of the PBLs show what the course expected you to be able to implement:
- PBL 1: build a bag of words, estimate word probabilities per class, classify an email, generate a message from the model.
- PBL 2: discretise continuous variables, define the graph, estimate CPTs from data, build and query a Bayesian network with evidence.
- PBL 3: build a transition matrix from grid neighbours, sensor (observation) matrices from the discrepancy between expected and actual readings, simulate a robot walk, then filter, smooth and run Viterbi.
- PBL 4: write a utility function and choose the action that maximises expected utility given evidence.

The two exams (14 and 28 Nov 2024) were multiple-choice on theory; no questions were downloaded.

## Glossary (ES → EN)
| Español | English note |
|---|---|
| Incertidumbre | [[Joint distribution]], [[Conditional Independence]] |
| Independencia condicional | [[Conditional Independence]] |
| Teorema de Bayes | [[Bayes' theorem]] |
| Bolsa de palabras | [[Bag-of-Words Model]] |
| Clasificador bayesiano ingenuo | [[Naive Bayes Classifier]] |
| Red bayesiana | [[Bayesian Network]] |
| Tabla de probabilidad condicional | [[Bayesian Network]] |
| Eliminación de variables | [[Variable Elimination]] |
| Modelo oculto de Markov | [[Hidden Markov Model]] |
| Filtrado | [[Forward Algorithm]] |
| Suavizado | [[Forward-Backward Algorithm]] |
| Secuencia más probable | [[Viterbi Algorithm]] |
| Función de utilidad | [[Utility function]] |
| Utilidad esperada | [[Expected utility]] |
| Red de decisión / diagrama de influencia | [[Decision Network]] |
| Valor de la información | [[Expected Value of Perfect Information]] |

## Open questions
- [ ] No slides, notebooks or exam questions were downloaded; only the four PBL specs and reading lists. Everything else is canonical AIMA (4e, ch. 12-14 and 16). Check the notes against anything you still have from class.
- [ ] Which concepts were taught in which Módulo (the map above is inferred).
- [ ] Which Python library PBL 2 used for the network (the spec only names `graph`, `values`, `probabilities`, `tables`).
- [ ] Not written: particle filtering beyond a paragraph in [[Kalman Filter]]; dynamic Bayesian networks beyond a paragraph in [[Hidden Markov Model]].
- [ ] The two 07 Utility Theory notes ([[Expected utility]], [[Utility function]]) will be extended again by the Mathematics of Portfolios batch.
