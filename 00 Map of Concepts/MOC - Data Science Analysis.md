---
subject: Data Science Analysis
type: MOC
course_code: TC2004B
course_name_es: "Análisis de ciencia de datos"
domain: multiple
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - data-science-analysis
---
## Where the notes live

A five-week Tec class taught in Spanish, built around a challenge (the Reto): predict production conditions that minimise energy use. Notes are filed by concept:

- `06 Machine Learning & AI/Machine Learning/Data Science Process/` (CRISP-DM, data types)
- `06 Machine Learning & AI/Machine Learning/Data Preparation/` (EDA, missing data, outliers, encoding, features, resampling)
- `06 Machine Learning & AI/Machine Learning/Classification/` (trees, forests, logistic regression, SVM, kNN, naive Bayes)
- `06 Machine Learning & AI/Machine Learning/Model Evaluation/` (splits, metrics, ROC, CV, tuning, bias-variance)
- `06 Machine Learning & AI/Machine Learning/` root (Regularization, Recommender Systems)
- `02 Probability & Statistics/Statistical Inference/` (Sampling Techniques)
- `06 Machine Learning & AI/Deep Learning/` (Fully-connected Neural Networks)
- `09 Computer Science & Data Engineering/Python for Data Science/` (Pandas) and `.../Data Governance & Business Case/` (ethics)

New notes carry `course_code: TC2004B` and the tag `data-science-analysis`. Two MA2003B notes were extended rather than duplicated ([[Data Scaling and Standardization]], [[Multiple Linear Regression]]); they keep their MA2003B code and are listed under their module below.

```base
views:
  - type: table
    name: "Data Science Analysis notes"
    filters:
      and:
        - 'note.course_code == "TC2004B"'
    groupBy:
      property: note.course_unit
      direction: ASC
    order:
      - file.name
      - note.unit
      - note.status
```

## Concept narrative

The class follows the CRISP-DM cycle. Module 1 frames a data project: business understanding, the kinds of data and the measurement scales that decide which summaries and models apply, and the ethical and privacy duties that come with personal data. Module 2 is data understanding and preparation in pandas: explore, find and impute missing values, detect outliers, rescale, encode categories and build new features.

Module 3 is modelling. Decision trees choose splits by entropy or Gini, random forests average many decorrelated trees, and logistic regression, SVMs, kNN and naive Bayes give other decision boundaries. Imbalanced classes are handled by resampling the training data, and multiple regression returns as the regression model, with F tests on $R^2$. Module 4 asks how good a model really is: hold-out splits and cross-validation, metrics from the confusion matrix, ROC and AUC, grid and random hyperparameter search, and the bias-variance trade-off behind overfitting, controlled by regularization and early stopping. The module ends with multilayer perceptrons. Module 5 is the Reto's final exam, report and video.

## Concept map

### Módulo 1: Introducción a la ciencia de datos
- [[CRISP-DM]]: six phases, business understanding → deployment, iterative
- [[Types of Data]]: nominal, ordinal, interval, ratio; structured vs unstructured
- [[Descriptive, Predictive and Prescriptive Analytics]]: what happened, what will happen, what to do; BI, OLTP vs OLAP
- [[Data Ethics and Privacy]]: consent, anonymisation, bias, accountability

### Módulo 2: Adquisición y preparación de datos
- [[Pandas DataFrames]]: Series/DataFrame, `loc`/`iloc`, `groupby`, `merge`, tidy data
- [[Exploratory Data Analysis]]: summaries, distributions, correlations before modelling
- [[Missing Data Handling]]: MCAR/MAR/MNAR, deletion vs mean/median/mode/kNN imputation
- [[Outlier Detection]]: z-score, IQR fences $Q_1-1.5\,IQR$, $Q_3+1.5\,IQR$, Isolation Forest
- [[Data Scaling and Standardization]] (extended, MA2003B): z-score, min-max, robust $(x-\text{median})/IQR$, decimal scaling $v/10^j$
- [[Feature Engineering]]: derived and aggregated features, date parts, interactions
- [[Feature Selection]]: filter, wrapper (forward/backward, RFE), embedded (lasso, importances); select inside CV
- [[Sampling Techniques]]: SRS, systematic, stratified ($n_h\propto W_hS_h$), cluster; sampling bias, IID

### Módulo 3: Modelación y visualización
- [[Categorical Encoding]]: one-hot, ordinal, label encoding; dummy trap
- [[Imbalanced Data Resampling]]: undersampling, SMOTE, ADASYN, resample the training fold only
- [[Decision Tree]]: entropy $-\sum p_k\log_2p_k$, Gini $1-\sum p_k^2$, information gain, gain ratio, pruning
- [[Random Forest]]: bagging + random feature subsets, out-of-bag error, feature importance
- [[Logistic Regression]]: $\Pr(y=1\mid x)=\sigma(\beta^\top x)$, log-odds, MLE
- [[Support Vector Machine]]: maximum margin, soft margin $C$, kernels
- [[k-Nearest Neighbors]]: majority vote of the $k$ nearest points; scale-sensitive
- [[Naive Bayes Classifier]]: $\Pr(y\mid x)\propto\Pr(y)\prod_j\Pr(x_j\mid y)$
- [[Multiple Linear Regression]] (extended, MA2003B): $R^2$, overall F test, nested-model F test, standardized coefficients
- [[Recommender Systems]]: association rules (support, confidence, lift), collaborative filtering

### Módulo 4: Evaluación de modelos
- [[Train-Validation-Test Split]]: hold-out, stratification, leakage
- [[Cross-Validation]]: $k$-fold, stratified, LOO; $\text{CV}_k=\frac1k\sum E_i$
- [[Classification Metrics]]: precision, recall, $F_1=\frac{2TP}{2TP+FP+FN}$, macro/micro averaging
- [[ROC Curve and AUC]]: TPR vs FPR over thresholds; AUC $=\Pr(s^+>s^-)$
- [[Hyperparameter Search]]: grid vs random search, nested CV
- [[Model Calibration]]: fitting the model to data; reliability diagram, Brier score, Platt and isotonic; correcting for resampling
- [[Bias-Variance Tradeoff]]: $\text{MSE}=\sigma^2+\text{bias}^2+\text{variance}$
- [[Regularization]]: ridge, lasso (soft-threshold), elastic net, early stopping, pruning
- [[Fully-connected Neural Networks]]: MLP, backpropagation, key hyperparameters

### Módulo 5: Reto
Final exam, report and video for the challenge. The week-5 syllabus topics (model calibration, feature selection, model selection) are linked above under Módulos 2 and 4.

## Key dependency chains

```
CRISP-DM ─> Types of Data ─> EDA ─> Missing Data / Outliers ─> Scaling / Encoding / Feature Engineering
                                                                      │
Shannon entropy ─> Decision Tree ─> Random Forest                    v
Likelihood / MLE ─> Logistic Regression ─> Fully-connected NN   (models: tree, SVM, kNN, NB, LR)
                                                                      │
Train-Validation-Test Split ─> Cross-Validation ─> Hyperparameter Search
            │                         │
            v                         v
   Classification Metrics ─> ROC Curve and AUC      Bias-Variance Tradeoff ─> Regularization
Imbalanced Data Resampling ─> (fit inside training folds only)
```

## Exam focus

- Computing entropy, Gini, information gain and gain ratio for a split (the loan example).
- Confusion-matrix metrics by hand, and choosing a metric for imbalanced data.
- Why scaling, imputation and resampling must be fitted on the training data only.
- Reading a ROC curve and interpreting AUC; comparing grid and random search; diagnosing over- and underfitting.
- Typical question types: pick a preprocessing pipeline for a described data set; compare models with cross-validated macro $F_1$; interpret an MLR output ($R^2$, F test, coefficients).

## Glossary (ES → EN)

| Español | English note |
|---|---|
| Ciencia de datos, proceso de analítica | [[CRISP-DM]] |
| Analítica descriptiva, predictiva y prescriptiva | [[Descriptive, Predictive and Prescriptive Analytics]] |
| Técnicas de muestreo, población y muestra, sesgo | [[Sampling Techniques]] |
| Selección de variables | [[Feature Selection]] |
| Calibración del modelo | [[Model Calibration]] |
| Tipos de datos, escalas de medición | [[Types of Data]] |
| Responsabilidad y ética en el análisis de datos | [[Data Ethics and Privacy]] |
| Análisis exploratorio de datos | [[Exploratory Data Analysis]] |
| Datos faltantes, imputación | [[Missing Data Handling]] |
| Valores atípicos | [[Outlier Detection]] |
| Normalización, escalamiento | [[Data Scaling and Standardization]] |
| Codificación de variables categóricas | [[Categorical Encoding]] |
| Construcción de nuevos atributos | [[Feature Engineering]] |
| Remuestreo, clases desbalanceadas | [[Imbalanced Data Resampling]] |
| Árboles de decisión, ganancia de información | [[Decision Tree]] |
| Bosque aleatorio | [[Random Forest]] |
| Regresión logística | [[Logistic Regression]] |
| Máquina de vectores de soporte | [[Support Vector Machine]] |
| Vecinos más cercanos | [[k-Nearest Neighbors]] |
| Clasificador bayesiano ingenuo | [[Naive Bayes Classifier]] |
| Regresión lineal múltiple | [[Multiple Linear Regression]] |
| Sistemas de recomendación, reglas de asociación | [[Recommender Systems]] |
| Partición entrenamiento/prueba | [[Train-Validation-Test Split]] |
| Validación cruzada | [[Cross-Validation]] |
| Matriz de confusión, precisión, exhaustividad (recall) | [[Classification Metrics]] |
| Curva ROC, área bajo la curva | [[ROC Curve and AUC]] |
| Ajuste de hiperparámetros | [[Hyperparameter Search]] |
| Sobreajuste, subajuste, sesgo y varianza | [[Bias-Variance Tradeoff]] |
| Regularización, early stopping | [[Regularization]] |
| Perceptrón multicapa, redes neuronales | [[Fully-connected Neural Networks]] |

## Open questions

- [ ] Recommender systems: not on the syllabus; the sources only name them (an M3 slide example and an activity title). Raúl does not recall them but chose to keep the note (2026-12-20); [[Recommender Systems]] stays seeding.
- [x] "Model calibration" (syllabus week 5): Raúl confirmed it meant both fitting the model to the data and probability calibration; [[Model Calibration]] covers both (2026-12-20).
- [ ] Confirm the correction: the M3 metrics slide equates $F_1$ with the Jaccard index; the note says $J=F_1/(2-F_1)$ ([[Classification Metrics]]).
- [ ] Confirm the correction of the robust-scaling formula in [[Data Scaling and Standardization]] (MA2003B line).
- [ ] The SVC notebook comment on $C$ points the wrong way; flagged in a warning callout in [[Support Vector Machine]].
- [ ] Not ingested: Prophet and the forecasting part of the Forecasting notebook (Isolation Forest was used); Colab, Git and Matplotlib/Seaborn tool slides; the ANOVA slides (covered by [[One-Way ANOVA]]); the energy-and-buildings research paper; the ml_hwk, McDonald's-menu and student-stress notebooks; assignment pages and the Reto deliverables.
