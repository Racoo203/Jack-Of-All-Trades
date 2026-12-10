---
title: "Azure ML Command Jobs"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps), Module 3"
level: BSc
status: seeding
confidence: 0
source: "Microsoft Learn module text"
tags: [mlops, azure-ml]
---
## Run a script as a command job
When you have a script that trains a machine learning model, you can run it as a command job in Azure Machine Learning.
### Configure and submit a command job

To run a script as a command job, you need to configure and submit the job.

To configure a command job with the Python SDK (v2), you use the `command` function. To run a script, you need to specify values for the following parameters:

- `code`: The folder that includes the script to run.
- `command`: Specifies which file to run.
- `environment`: The necessary packages to be installed on the compute before running the command.
- `compute`: The compute to use to run the command.
- `display_name`: The name of the individual job.
- `experiment_name`: The name of the experiment the job belongs to.

You can configure a command job to run a file named `train.py`, on the compute cluster named `aml-cluster` with the following code:

```
from azure.ai.ml import command

# configure job
job = command(
    code="./src",
    command="python train.py",
    environment="AzureML-sklearn-0.24-ubuntu18.04-py37-cpu@latest",
    compute="aml-cluster",
    display_name="train-model",
    experiment_name="train-classification-model"
)
```

When your job is configured, you can submit it, which initiates the job and run the script:

```
# submit job
returned_job = ml_client.create_or_update(job)
```

You can monitor and review the job in the Azure Machine Learning studio. All jobs with the same experiment name are grouped under the same experiment. You can find an individual job using the specified display name.

All inputs and outputs of a command job are tracked. You can review which command you specified, which compute was used, and which environment was used to run the script on the specified compute.

## Use parameters in a command job
You can increase the flexibility of your scripts by using parameters. Imagine you created a script that trains a machine learning model. You can use the same script to train a model on different datasets, or using various hyperparameter values.
### Working with script arguments

To use parameters in a script, you must use a library such as `argparse` to read arguments passed to the script and assign them to variables.

For example, the following script reads an arguments named `training_data`, which specifies the path to the training data.

```
# import libraries
import argparse
import pandas as pd
from sklearn.linear_model import LogisticRegression

def main(args):
    # read data
    df = get_data(args.training_data)

# function that reads the data
def get_data(path):
    df = pd.read_csv(path)

    return df

def parse_args():
    # setup arg parser
    parser = argparse.ArgumentParser()

    # add arguments
    parser.add_argument("--training_data", dest='training_data',
                        type=str)

    # parse args
    args = parser.parse_args()

    # return args
    return args

# run script
if __name__ == "__main__":

    # parse args
    args = parse_args()

    # run main function
    main(args)
```

Any parameters you expect should be defined in the script. In the script, you can specify what type of value you expect for each parameter and whether you want to set a default value.

### Passing arguments to a script

To pass parameter values to a script, you need to provide the argument value in the command.

For example, if you would pass a parameter value when running a script in a terminal, you would use the following command:

Python

```
python train.py --training_data diabetes.csv
```

In the example, `diabetes.csv` is a local file. Alternatively, you could specify the path to a data asset created in the Azure Machine Learning workspace.

Similarly, when you want to pass a parameter value to a script you want to run as a command job, you specify the values in the command:

```
from azure.ai.ml import command

# configure job
job = command(
    code="./src",
    command="python train.py --training_data diabetes.csv",
    environment="AzureML-sklearn-0.24-ubuntu18.04-py37-cpu@latest",
    compute="aml-cluster",
    display_name="train-model",
    experiment_name="train-classification-model"
)
```

After submitting a command job, you can review the input and output parameters you specified.

## See also
[[Notebook to Script Conversion]], [[MLflow Tracking]], [[Azure Machine Learning Workspace and Compute]]
