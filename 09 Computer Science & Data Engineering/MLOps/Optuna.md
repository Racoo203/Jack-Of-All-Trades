---
title: "Optuna"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Tools (MLflow, Optuna, Kedro, GitHub, Docker)"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Akiba et al., Optuna (KDD 2019); Bergstra et al., Algorithms for Hyper-Parameter Optimization (NeurIPS 2011)"
tags: [mlops, hyperparameter-tuning]
---
## Definition
**Optuna** is a Python library for [[Hyperparameter Search]]. Its two main ideas are choosing the next trial from the results of the previous ones, and abandoning early the ones that are going badly.

- **Objective**: a function that receives a `trial`, builds a model with the values suggested and returns the score.
- **Trial**: one evaluation of the objective.
- **Study**: the set of trials, with a direction (minimise or maximise).
- **Sampler**: chooses the values. **Pruner**: decides which trials to stop.

## Properties
### The space is defined by the code
The values are requested while the function runs, so the space can have conditions: if the model is an SVM ask for $C$, and if it is a forest ask for the number of trees. A grid cannot express this without wasting combinations.

### How TPE chooses
The default sampler for one objective is the *Tree-structured Parzen Estimator*. For a loss $y$ to minimise:
1. Divide the past trials into the best fraction $\gamma$ and the rest, separated by the loss $y^*$.
2. Estimate two densities: $\ell(x)$ from the good ones and $g(x)$ from the others.
3. Draw candidates from $\ell$ and evaluate the one with the largest $\ell(x)/g(x)$: values frequent among the good and rare among the bad.

*Why that ratio.* The aim is to maximise the **expected improvement** $\mathrm{EI}(x)=\mathbb E[\max(y^*-y,0)\mid x]$. With $p(x\mid y)=\ell(x)$ if $y<y^*$ and $g(x)$ otherwise, and $P(y<y^*)=\gamma$, we have $p(x)=\gamma\ell(x)+(1-\gamma)g(x)$, and by Bayes
$$
\mathrm{EI}(x)=\frac{\ell(x)\int_{-\infty}^{y^*}(y^*-y)\,p(y)\,dy}{\gamma\,\ell(x)+(1-\gamma)\,g(x)}
\ \propto\ \left(\gamma+(1-\gamma)\frac{g(x)}{\ell(x)}\right)^{-1},
$$
since the integral does not depend on $x$. It increases with $\ell(x)/g(x)$. $\blacksquare$

The first trials (10 by default) are random, because there is nothing to learn from yet.

### Pruning
The objective reports partial results (`trial.report`) and asks whether to stop (`trial.should_prune`). The **median** rule stops a trial that is worse than the median of the previous ones at the same step. It saves a lot if early results predict the final ones. It can discard models that start slowly, such as those with a small learning rate.

### Precautions
- With many trials the best score is optimistic ([[Automated Machine Learning (AutoML)]]): confirm it on data that was not used.
- Use logarithmic scales for rates and penalties (`log=True`).
- Running trials in parallel loses some of the advantage: they are chosen without knowing the results of those still running.
- With a database as storage, a study can be resumed or shared between machines.

## Examples
```python
import numpy as np, optuna
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.metrics import roc_auc_score
from sklearn.model_selection import StratifiedKFold

def objective(trial):
    params = {
        "learning_rate": trial.suggest_float("learning_rate", 1e-3, 0.3, log=True),
        "max_depth": trial.suggest_int("max_depth", 2, 6),
        "subsample": trial.suggest_float("subsample", 0.5, 1.0),
    }
    folds, scores = StratifiedKFold(5, shuffle=True, random_state=0), []
    for k, (tr, va) in enumerate(folds.split(X, y)):
        m = GradientBoostingClassifier(n_estimators=60, random_state=0, **params)
        m.fit(X[tr], y[tr])
        scores.append(roc_auc_score(y[va], m.predict_proba(X[va])[:, 1]))
        trial.report(np.mean(scores), k)
        if trial.should_prune():
            raise optuna.TrialPruned()
    return np.mean(scores)

study = optuna.create_study(
    direction="maximize",
    sampler=optuna.samplers.TPESampler(seed=0),
    pruner=optuna.pruners.MedianPruner(n_startup_trials=5, n_warmup_steps=1),
)
study.optimize(objective, n_trials=20)
```
On a synthetic problem with 600 rows and 10% positives, 13 of the 20 trials were stopped early, and the best AUC was 0.906.

## See also
[[Hyperparameter Search]], [[MLflow Tracking]], [[Automated Machine Learning (AutoML)]], [[Cross-Validation]], [[Azure ML Command Jobs]], [[Multi-armed bandits]]
