---
title: "AutoML Featurization"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps), Module 2"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Original text; topic outline from the Microsoft Learn MLOps path"
tags: [mlops, azure-ml]
---
## Definition
**Featurization** in an AutoML run is the automatic preprocessing placed in front of each candidate algorithm. The unit that is trained and compared is therefore a *pipeline* (transformations followed by a model), not a bare model.

## Properties
### What is applied
- **Scaling**, always, for numeric columns. The scaler is part of the search, so different candidates may use different ones. See [[Data Scaling and Standardization]].
- **Optional steps**, on by default and configurable: imputing missing values, encoding categories, expanding dates into parts, and dropping columns that look like identifiers (almost every value distinct).

See [[Missing Data Handling]], [[Categorical Encoding]] and [[Feature Engineering]] for the techniques themselves.

### Data guardrails
Alongside featurization the run checks the data for class imbalance, missing values and very high cardinality. Each check reports one of three outcomes: nothing found, found and handled, or found and left for you to handle. The last two deserve reading before trusting any score.

### Why it must sit inside cross-validation
A scaler or imputer has parameters, such as a mean. If they are estimated on all the data before splitting, each validation fold has already influenced its own preprocessing and the score is optimistic. Fitting the whole pipeline inside each [[Cross-Validation]] fold avoids this.

### When to override it
- A numeric code (postcode, product id) is a category. Automatic type detection may treat it as a quantity.
- A missing value may carry information. "No last visit" is not the same as an average last visit, so add an indicator instead of only imputing.
- Domain features, such as visits this month divided by visits last month, are not invented by the tool.

## Examples
Tabular jobs read their training data as an `MLTABLE` asset, a folder holding the files plus a small definition of how to parse them. Overriding the defaults for the gym data:

```python
from azure.ai.ml import Input
from azure.ai.ml.automl import ColumnTransformer

train = Input(type="mltable", path="azureml:gym-churn-train:3")

job.set_featurization(
    mode="custom",
    column_name_and_types={"home_branch": "Categorical"},   # stored as an integer code
    transformer_params={"imputer": [
        ColumnTransformer(fields=["age"], parameters={"strategy": "median"})]},
)
```

## See also
[[Automated Machine Learning (AutoML)]], [[Data Scaling and Standardization]], [[Data Ingestion for Machine Learning]], [[Feature Engineering]], [[Categorical Encoding]], [[Missing Data Handling]]
