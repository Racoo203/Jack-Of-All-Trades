---
title: "Model Serialization"
domain: "Computer Science & Data Engineering"
course: "Python for Data Science"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Class 1, saving the model"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud1.ipynb and MUTLF; Python documentation, pickle; scikit-learn documentation, Model persistence"
tags: [cloud-computing, python, model-persistence]
---
## Definition
**Serialization** turns an object in memory into bytes that can be saved or sent, and deserialization rebuilds it. A trained model is serialized to use it in another program without training again.

In Python the general tool is `pickle`. `joblib` uses the same mechanism and is more efficient with large NumPy arrays.

## Properties
### Loading a pickle can execute code
The class notebook warns that the format is not safe. The reason is that a pickle file is not only data: it is a list of instructions to rebuild the object, and one of them is "call this function". Any object can choose which:

```python
import pickle

class Evil:
    def __reduce__(self):
        return (print, ("code ran while loading",))

pickle.loads(pickle.dumps(Evil()))      # prints the message
```

Instead of `print` it could delete files. `joblib.load` has the same problem. So load only files whose origin you trust, and never one uploaded by a user.

### The code is not in the file
A pickle stores the *name* of the class (`module.Class`) and the values, not the methods. So:
- if the module does not exist where it is loaded, `ModuleNotFoundError`;
- if the class changed, the old values are used with the new code, without a warning;
- a `lambda` cannot be saved, because it has no name to look for.

This is why the service needs the same packages, *with the same versions*, as the training. scikit-learn does not guarantee loading a model from another version, and warns when it notices.

### Save the preparation too
The model alone is not enough: the vectorizer, the scaler and the order of the columns are also needed. The FastAPI example of the class saves two files, `model.pkl` and `vectorizer.pkl`, which can end up from different trainings. A single `Pipeline` avoids it.

### Alternatives
<!-- ADDED: canonical, not in source notes -->
| Format | For | Executes code when loading |
|---|---|---|
| `pickle`, `joblib` | any Python object | yes |
| `skops` | scikit-learn | asks for approval of unknown types |
| ONNX | many models; also used outside Python | no |
| `safetensors` | the weights of neural networks | no |
| JSON | linear models: a few coefficients | no |

## Examples
```python
import joblib
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline

model = make_pipeline(TfidfVectorizer(), LogisticRegression())
model.fit(["good product", "bad service", "excellent", "terrible"], [1, 0, 1, 0])

joblib.dump(model, "model.joblib")
again = joblib.load("model.joblib")
again.predict(["good service"])         # text goes in directly
```

Next to the file, save the versions of Python and the packages, the date, the data used and the metrics. [[MLflow Tracking]] and a [[Model Registry]] do it automatically.

## See also
[[Model Serving API]], [[Model Registry]], [[FastAPI]], [[Azure ML Web Service Deployment]], [[Cloud Security]], [[Python Project Structure]]
