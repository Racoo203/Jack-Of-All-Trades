---
title: "Notebook to Script Conversion"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps), Module 3"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Original text; topic outline from the Microsoft Learn MLOps path"
tags: [mlops, azure-ml]
---
## Definition
Converting a notebook to a **script** turns exploratory code, run cell by cell by a person, into a program that runs from start to finish with no one watching. The logic can stay the same; what changes is that every input is explicit and every result is saved.

## Properties
### Why notebooks do not automate well
- **Hidden state**: cells can be run out of order, so the saved notebook may not reproduce its own output.
- **Implicit inputs**: paths and constants are scattered through the cells.
- **Hard to test**: a cell cannot be imported and called.
- **Noisy diffs**: outputs are stored in the same file as the code.

### Procedure
1. **Restart and run all.** If this fails, fix it before converting anything.
2. **Delete what only a human reads**: previews, summary tables, exploratory plots. Keep log messages that would help diagnose a failed run.
3. **Group the rest into functions**, each with one job and no global variables. A natural split is load, split, train, evaluate.
4. **Move constants to arguments**: paths, seed, hyperparameters. See [[Azure ML Command Jobs]].
5. **Add an entry point**, `if __name__ == "__main__":`, so the file can be imported by tests without training a model.
6. **Run it in a terminal on a small sample**, in the same environment the job will use.

### What functions buy you
A function that depends only on its arguments can be tested on a five-row table in milliseconds. It can also be shared between training and serving, which removes one source of training-serving skew (see [[Real-time vs Batch Deployment]]).

## Examples
A script for the gym data, with the split as a testable function:

```python
import argparse
import pandas as pd
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import roc_auc_score

def split_by_month(df, first_valid_month):
    """Past for training, future for validation: no shuffling across time."""
    past = df["month"] < first_valid_month
    return df[past], df[~past]

def main(args):
    df = pd.read_parquet(args.data)
    train, valid = split_by_month(df, args.first_valid_month)
    features = ["visits", "tenure_days", "age"]
    model = RandomForestClassifier(args.trees, random_state=args.seed)
    model.fit(train[features], train["cancelled_60d"])
    score = model.predict_proba(valid[features])[:, 1]
    print("valid_auc", roc_auc_score(valid["cancelled_60d"], score))

if __name__ == "__main__":
    p = argparse.ArgumentParser()
    p.add_argument("--data", required=True)
    p.add_argument("--first_valid_month", required=True)
    p.add_argument("--trees", type=int, default=200)
    p.add_argument("--seed", type=int, default=7)
    main(p.parse_args())
```

And a test that needs neither the real data nor a model:

```python
def test_split_keeps_time_order():
    df = pd.DataFrame({"month": ["2026-01", "2026-02", "2026-03"]})
    train, valid = split_by_month(df, "2026-03")
    assert list(train["month"]) == ["2026-01", "2026-02"]
    assert list(valid["month"]) == ["2026-03"]
```

## See also
[[Azure ML Command Jobs]], [[MLflow Tracking]], [[Train-Validation-Test Split]], [[Python Project Structure]], [[Git and GitHub Workflow]]
