---
title: "Python Project Structure"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Python projects"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Python Packaging User Guide"
tags: [mlops, python, packaging]
---
## Definition
A **Python project** is a folder arranged so that anyone can install it, run it and test it with a few known commands. It separates four things that a notebook mixes: code, configuration, data and results.

```
gym-churn/
├── pyproject.toml        # name, dependencies, tool settings
├── requirements.lock     # exact versions, generated
├── README.md             # what it does and how to run it
├── src/churn/            # the importable package
│   ├── __init__.py
│   ├── features.py
│   └── train.py
├── tests/test_features.py
├── conf/params.yml       # values that change between runs
├── notebooks/            # exploration only
└── data/                 # not in git
```

## Properties
### `pyproject.toml`
One file describes the project:
```toml
[project]
name = "churn"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = ["pandas>=3,<4", "scikit-learn>=1.8,<2"]

[project.optional-dependencies]
dev = ["pytest", "ruff"]

[project.scripts]
churn-train = "churn.train:main"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```
`pip install -e ".[dev]"` installs it in *editable* mode: `import churn` works from anywhere, and changes in the code take effect without reinstalling.

### One environment per project
A **virtual environment** (`python -m venv .venv`) has its own packages, so two projects can need different versions of the same library.

There are two lists of dependencies, with different purposes:
- **ranges** in `pyproject.toml`: what the code is compatible with;
- **a lock file**: the exact version of every package, including the indirect ones and the test tools. It is generated (`uv lock`, `pip-compile`) and used in training and deployment.

Without the lock file, the same code can give another result next month, or stop working.

### Why `src/`
With the package inside `src/`, Python cannot import it by accident from the current folder. The tests run against the *installed* package, so a missing file or dependency shows up on your machine and not on someone else's.

### What stays out of the repository
Data, trained models, credentials and the environment itself. They go in `.gitignore`, and the README says where to get them. Credentials are read from environment variables. See [[Git and GitHub Workflow]].

### Configuration is not code
Paths, dates and hyperparameters live in a file or in arguments. Then a run is described by *code version + configuration + data version*, which is what [[MLflow Tracking]] should record.

## Examples
**A new teammate's first day**, if the structure is right:
```bash
git clone <repository> && cd gym-churn
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.lock && pip install --no-deps -e .
pytest
churn-train --config conf/params.yml
```
If any step needs an explanation in person, the project is missing something.

## See also
[[Notebook to Script Conversion]], [[Git and GitHub Workflow]], [[Docker Containers]], [[Kedro]], [[CI-CD for Machine Learning]]
