---
title: "Time Series Cross-Validation"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Semana 8 - Suavizado exponencial y benchmark"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): semana-08 slides, notebook N5, propuesta section 8; Hyndman and Athanasopoulos, Forecasting: Principles and Practice"
tags: [models-tda, time-series, model-evaluation]
---

## Definition
**Time series cross-validation** evaluates a forecasting method only on data that comes after the data it was trained on. The basic version is a single chronological split: train on $y_1,\dots,y_T$, test on $y_{T+1},\dots,y_{T+h}$. **Rolling-origin evaluation** (evaluation on a rolling forecasting origin) repeats this from several origins $T_1<T_2<\dots<T_K$: for each origin the model is refitted on $y_1,\dots,y_{T_k}$, forecasts $h$ steps ahead, and the errors are averaged over the origins. In the *expanding-window* version the training set grows; in the *sliding-window* version it has fixed length.

## Properties
### Why random splits are wrong
A random train/test split (ordinary $K$-fold) puts future observations in the training set and lets autocorrelated neighbours of each test point leak information. The error estimate is then optimistic. In the course's week-5 opening problem, a regression with a random split reports a very high $R^2$ yet fails to forecast the last year.

### Leakage rules
- Fit every preprocessing step (scalers, differencing parameters, Box-Cox $\lambda$) on the training part only.
- Shuffling *within* the training windows is fine; the test windows must always come after.
- Compare all models on the same origins and horizons.

### Forecasting schemes in finance (BE367)
Three ways to obtain one-step forecasts over a test period, with first training sample of size $R$:

| Scheme | Data used for the forecast at time $t$ | Best when |
|---|---|---|
| Static (fixed) | always the first $R$ observations | estimation is expensive |
| Recursive (expanding) | all observations up to $t$ | parameters are stable |
| Rolling (sliding) | the last $R$ observations | parameters change slowly |

A rolling window forgets old regimes but has higher estimation variance. The forecasts of two models are then compared with the [[Diebold-Mariano Test]].

### Why several origins
One test window can favour a model by chance (a level shift, an unusual year). Averaging over $K$ origins reduces this variance and shows whether a ranking is stable. `sklearn.model_selection.TimeSeriesSplit(n_splits, test_size, gap)` produces expanding-window folds; `gap` leaves a buffer between train and test.

## Examples
Course week-8 benchmark: horizon $h=12$ months and 5 origins spaced 12 months apart near the end of the series. Each of the five models (seasonal naive, Holt-Winters, airline SARIMA, LSTM, Transformer) is refitted at each origin, and MAE, RMSE and MASE ([[Forecast Accuracy Measures]]) are averaged per model. The opening slide shows a single split where the LSTM wins and asks whether that result is reliable or luck of the split.

## See also
[[Forecast Accuracy Measures]], [[Holt-Winters Method]], [[SARIMA Model]], [[Recurrent Neural Networks]], [[Prediction]], [[Diebold-Mariano Test]], [[Stock Return Predictability]]
