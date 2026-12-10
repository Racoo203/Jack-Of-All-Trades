---
title: "MLflow Tracking"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps), Modules 2-3"
level: BSc
status: seeding
confidence: 0
source: "Microsoft Learn module text"
tags: [mlops, azure-ml]
---
## Configure MLflow for model tracking in notebooks
Working in a notebook lets you experiment interactively and iterate quickly. To make that experimentation meaningful, you need to track what you try. Without tracking, it's easy to lose sight of which configuration produced which result.

**MLflow** is an open-source library for tracking and managing your machine learning experiments. In particular, **MLflow Tracking** is a component of MLflow that logs everything about the model you're training, such as **parameters**, **metrics**, and **artifacts**. This means you can compare your notebook runs directly against the models AutoML trained, all in one place.

To use MLflow in notebooks in the Azure Machine Learning workspace, you need to install the necessary libraries and set Azure Machine Learning as the tracking store.

### Configure MLflow in notebooks

You can create and edit notebooks within Azure Machine Learning or on a local device.

#### Use Azure Machine Learning notebooks

Within the Azure Machine Learning workspace, you can create notebooks and connect the notebooks to an Azure Machine Learning managed **compute instance**.

When you're running a notebook on a compute instance, MLflow is already configured, and ready to be used.

To verify that the necessary packages are installed, you can run the following code:

```
pip show mlflow
pip show azureml-mlflow
```

The `mlflow` package is the open-source library. The `azureml-mlflow` package contains the integration code of Azure Machine Learning with MLflow.

#### Use MLflow on a local device

When you prefer working in notebooks on a local device, you can also make use of MLflow. You need to configure MLflow by completing the following steps:
1. Install the `mlflow` and `azureml-mlflow` package.
```
pip install mlflow
pip install azureml-mlflow
```
2. Navigate to the Azure Machine Learning studio.    
3. Select the name of the workspace you're working on in the top right corner of the studio.
4. Select **View all properties in Azure portal**. A new tab opens to take you to the Azure Machine Learning service in the Azure portal.
5. Copy the value of the **MLflow tracking URI**.
![[Pasted image 20261127011113.png]]
6. Use the following code in your local notebook to configure MLflow to point to the Azure Machine Learning workspace, and set it to the workspace tracking URI.
```
mlflow.set_tracking_uri("MLFLOW-TRACKING-URI")
```

When you configured MLflow to track your model's results and store it in your Azure Machine Learning workspace, you're ready to experiment in a notebook.

## Train and track models in notebooks
As a data scientist, you use notebooks to experiment and train models. To group model training results, you use **experiments**. To track model metrics with MLflow when training a model in a notebook, you can use MLflow's logging capabilities.

### Create a MLflow experiment

You can create a MLflow experiment, which allows you to group runs. If you don't create an experiment, MLflow assumes the default experiment with name `Default`.

To create an experiment, run the following command in a notebook:

```
import mlflow

mlflow.set_experiment(experiment_name="heart-condition-classifier")
```

### Log results with MLflow

Now, you're ready to train your model. To start a run tracked by MLflow, you use `start_run()`. Next, to track the model, you can:

- Enable **autologging**.
- Use **custom logging**.

#### Enable autologging

MLflow supports automatic logging for popular machine learning libraries. When you enable autologging, MLflow instructs your framework to log metrics, parameters, artifacts, and models automatically. You don't need to specify what to log as the framework decides what's relevant.

You can turn on autologging by calling `mlflow.autolog()` before your training code. You can also use the framework-specific method, such as `mlflow.xgboost.autolog()`, for more granular control.

A notebook cell that trains and tracks a classification model using autologging can be similar to the following code example:

```
from xgboost import XGBClassifier

with mlflow.start_run():
    mlflow.autolog()

    model = XGBClassifier(eval_metric="logloss")
    model.fit(X_train, y_train, eval_set=[(X_test, y_test)], verbose=False)
```

Within the active run, `mlflow.autolog()` logs the parameters, metrics, artifacts, and model selected by the framework integration.

When the job completes, you can review all logged metrics in the studio.

![[Pasted image 20261127011645.png]]

#### Use custom logging

Additionally, you can manually log your model with MLflow. Manually logging models is helpful when you want to log supplementary or custom information that isn't logged through autologging.

> [!NOTE] Note
> You can choose to only use custom logging, or use custom logging in combination with autologging.

Common functions used with custom logging are:

- `mlflow.log_param()`: Logs a single key-value parameter. Use this function for an input parameter you want to log.
- `mlflow.log_metric()`: Logs a single key-value metric. Value must be a number. Use this function for any output you want to store with the run.
- `mlflow.log_figure()`: Logs a matplotlib figure directly as an artifact.
- `mlflow.log_image()`: Logs a numpy or PIL image as an artifact.
- `mlflow.log_artifact()`: Logs any existing file as an artifact.
- `mlflow.log_model()`: Logs a model. Use this function to create a MLflow model, which can include a custom signature, environment, and input examples.

To use custom logging in a notebook, start a run and log any metric you want:

```
from xgboost import XGBClassifier
from sklearn.metrics import accuracy_score

with mlflow.start_run():
    model = XGBClassifier(eval_metric="logloss")
    model.fit(X_train, y_train, eval_set=[(X_test, y_test)], verbose=False)
    y_pred = model.predict(X_test)

    accuracy = accuracy_score(y_test, y_pred)
    mlflow.log_metric("accuracy", accuracy)
```

Custom logging gives you more flexibility, but also creates more work as you have to define any parameter, metric, or artifact you want to log.

When the job completes, you can review all logged metrics in the studio.

![[Pasted image 20261127011907.png]]

## Track metrics with MLflow
When you train a model with a script, you can include MLflow in the scripts to track any parameters, metrics, and artifacts. When you run the script as a job in Azure Machine Learning, you're able to review all input parameters and outputs for each run.

### Understand MLflow

MLflow is an open-source platform, designed to manage the complete machine learning lifecycle. As it's open source, it can be used when training models on different platforms. Here, we explore how we can integrate MLflow with Azure Machine Learning jobs.

There are two options to track machine learning jobs with MLflow:

- Enable autologging using `mlflow.autolog()`
- Use logging functions to track custom metrics using `mlflow.log_*`

Before you can use either of these options, you need to set up the environment to use MLflow.

### Include MLflow in the environment

To use MLflow during training job, the `mlflow` and `azureml-mlflow` pip packages need to be installed on the compute executing the script. Therefore, you need to include these two packages in the environment. You can create an environment by referring to a YAML file that describes the Conda environment. As part of the Conda environment, you can include these two packages.

For example, in this custom environment `mlflow` and `azureml-mlflow` are installed using pip:
```
name: mlflow-env
channels:
  - conda-forge
dependencies:
  - python=3.10
  - pip
  - pip:
    - numpy
    - pandas
    - scikit-learn
    - matplotlib
    - mlflow
    - azureml-mlflow
```

Once the environment is defined and registered, make sure to refer to it when submitting a job.
### Enable autologging

When working with one of the common libraries for machine learning, you can enable autologging in MLflow. Autologging logs parameters, metrics, and model artifacts without anyone needing to specify what needs to be logged.

Autologging is supported for the following libraries:

- Scikit-learn
- TensorFlow and Keras
- XGBoost
- LightGBM
- Spark
- Fastai
- Pytorch

To enable autologging, add the following code to your training script:

```
import mlflow

mlflow.autolog()
```
### Log metrics with MLflow

In your training script, you can decide whatever custom metric you want to log with MLflow.

Depending on the type of value you want to log, use the MLflow command to store the metric with the experiment run:

- `mlflow.log_param()`: Log single key-value parameter. Use this function for an input parameter you want to log.
- `mlflow.log_metric()`: Log single key-value metric. Value must be a number. Use this function for any output you want to store with the run.
- `mlflow.log_figure()`: Log a matplotlib figure directly as an artifact. Use this function to log plots without saving them to disk first.
- `mlflow.log_image()`: Log a numpy or PIL image object as an artifact. Use this function to log images directly without saving them to disk first.

To add MLflow to an existing training script, you can add the following code:

```
import mlflow

reg_rate = 0.1
mlflow.log_param("Regularization rate", reg_rate)
```
### Submit the job

Finally, you need to submit the training script as a job in Azure Machine Learning. When you use MLflow in a training script, all tracked parameters, metrics, and artifacts are stored with the job run. You can review them for each run after submitting the job.

You configure the job as usual. You only need to make sure that the environment you refer to in the job includes the necessary packages, and the script describes which metrics you want to log.


To search experiments and retrieve runs and metrics afterwards, see [[Querying MLflow Runs]].

## See also
[[Azure ML Command Jobs]], [[Automated Machine Learning (AutoML)]], [[Notebook to Script Conversion]], [[Querying MLflow Runs]]
