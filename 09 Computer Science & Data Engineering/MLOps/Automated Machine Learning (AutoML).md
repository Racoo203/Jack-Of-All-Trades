---
title: "Automated Machine Learning (AutoML)"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps), Module 2"
level: BSc
status: seeding
confidence: 0
source: "Microsoft Learn module text"
tags: [mlops, azure-ml]
---
## Run an automated machine learning experiment
To run an automated machine learning (AutoML) experiment, you can configure and submit the job with the Python SDK.

The algorithms AutoML uses depends on the task you specify. For example, when you want to train a classification model, AutoML chooses from a list of classification algorithms:

- Logistic Regression
- Light Gradient Boosting Machine (GBM)
- Decision Tree
- Random Forest
- Naive Bayes
- Linear Support Vector Machine (SVM)
- XGBoost
- And others...

### Restrict algorithm selection

By default, AutoML randomly selects from the full range of algorithms for the specified task. You can choose to block individual algorithms from being selected; which can be useful if you know that your data isn't suited to a particular type of algorithm. You can block certain algorithms if you have to comply with a policy that restricts the type of machine learning algorithms you can use in your organization.

### Configure an AutoML experiment

When you use the Python SDK (v2) to configure an AutoML experiment or job, you configure the experiment using the `automl` class. For classification, you use the `automl.classification` function as shown in the following example:

```
from azure.ai.ml import automl

# configure the classification job
classification_job = automl.classification(
    compute="aml-cluster",
    experiment_name="auto-ml-class-dev",
    training_data=my_training_data_input,
    target_column_name="Diabetic",
    primary_metric="accuracy",
    n_cross_validations=5,
    enable_model_explainability=True
)
```


> [!NOTE] Note
> AutoML needs a MLTable data asset as input. In the example, `my_training_data_input` refers to a MLTable data asset created in the Azure Machine Learning workspace.
#### Specify the primary metric

One of the most important settings you must specify is the **primary_metric**. AutoML uses the primary metric to rank all trained models and select the best one. Azure Machine Learning supports a set of named metrics for each task type.

To retrieve the list of metrics available when you want to train a classification model, you can use the **ClassificationPrimaryMetrics** function as shown here:

```
from azure.ai.ml.automl import ClassificationPrimaryMetrics

list(ClassificationPrimaryMetrics)
```
#### Set the limits

Each model AutoML trains consumes compute resources. To control costs and training time, you can set limits on an AutoML job using `set_limits()`.

There are several options to set limits to an AutoML experiment:

- `timeout_minutes`: Number of minutes after which the complete AutoML experiment is terminated.
- `trial_timeout_minutes`: Maximum number of minutes one trial can take.
- `max_trials`: Maximum number of trials, or models that are trained.
- `enable_early_termination`: Whether to end the experiment if the score isn't improving in the short term.

```
classification_job.set_limits(
    timeout_minutes=60, 
    trial_timeout_minutes=20, 
    max_trials=5,
    enable_early_termination=True,
)
```

To save time, you can also run multiple trials in parallel. When you use a compute cluster, you can have as many parallel trials as you have nodes. The maximum number of parallel trials is therefore related to the maximum number of nodes your compute cluster has. If you want to set the maximum number of parallel trials to be less than the maximum number of nodes, you can use `max_concurrent_trials`.
#### Set the training properties

AutoML tries various combinations of featurization and algorithms to train a machine learning model. If you already know that certain algorithms aren't well-suited for your data, you can exclude (or include) a subset of the available algorithms.

You can also choose whether you want to allow AutoML to use ensemble models.

### Submit an AutoML experiment

You can submit an AutoML job with the following code:

```
# submit the AutoML job
returned_job = ml_client.jobs.create_or_update(
    classification_job
)
```

You can monitor AutoML job runs in the Azure Machine Learning studio. To get a direct link to the AutoML job by running the following code:

```
aml_url = returned_job.studio_url
print("Monitor your job at", aml_url)
```

## Evaluate and compare models
When an automated machine learning (AutoML) experiment finishes, you want to review the models that were trained and decide which one performed best.

In the Azure Machine Learning studio, you can select an AutoML experiment to explore its details.

On the **Overview** page of the AutoML experiment run, you can review the input data asset and the summary of the best model. To explore all models that were trained, you can select the **Models** tab:
![[Pasted image 20261127010718.png]]

### Explore preprocessing steps

When you enabled featurization for your AutoML experiment, data guardrails are automatically applied too. The three data guardrails that are supported for classification models are:

- Class balancing detection.
- Missing feature values imputation.
- High cardinality feature detection.

Each of these data guardrails show one of three possible states:

- **Passed**: No problems were detected and no action is required.
- **Done**: Changes were applied to your data. You should review the changes AutoML made to your data.
- **Alerted**: An issue was detected but couldn't be fixed. You should review the data to fix the issue.

Next to data guardrails, AutoML can apply scaling and normalization techniques to each model that is trained. You can review the technique applied in the list of models under **Algorithm name**.

For example, the algorithm name of a model listed can be `MaxAbsScaler, LightGBM`. `MaxAbsScaler` refers to a scaling technique where each feature is scaled by its maximum absolute value. `LightGBM` refers to the classification algorithm used to train the model.
### Retrieve the best run and its model

When you're reviewing the models in AutoML, you can easily identify the best run based on the primary metric you specified. In the Azure Machine Learning studio, the models are automatically sorted to show the best performing model at the top.

In the **Models** tab of the AutoML experiment, you can **edit the columns** if you want to show other metrics in the same overview. By creating a more comprehensive overview that includes various metrics, it can be easier to compare models.

To explore a model even further, you can generate explanations for each model that was trained. When configuring an AutoML experiment, you can specify that explanations should be generated for the best performing model. If however, you're interested in the interpretability of another model, you can select the model in the overview and select **Explain model**.

> [!NOTE] Note
> Explaining a model is an approximation to the model's interpretability. Specifically, explanations will estimate the relative importance of features on the target feature (what the model is trained to predict). Learn more about model interpretability.

AutoML gives you a strong starting point — it searches broadly and surfaces the best algorithm and preprocessing combination for your data. But sometimes you want to go further: adjust hyperparameters, engineer custom features, or test an approach that AutoML doesn't cover. That's where notebooks come in.

## See also
[[AutoML Featurization]], [[MLflow Tracking]], [[Responsible AI Dashboard]], [[Model Selection Criteria for Regression]]
