---
title: "Git and GitHub Workflow"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Tools (MLflow, Optuna, Kedro, GitHub, Docker)"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Chacon and Straub, Pro Git"
tags: [mlops, git]
---
## Definition
**Git** is a version control system: it keeps the history of a folder as a sequence of snapshots. **GitHub** is a service that hosts Git repositories and adds reviews, issues and automation.

- **Commit**: a snapshot of the project, with author, date, message and a pointer to the previous commit.
- **Branch**: a movable name that points to a commit.
- **Merge**: joins the history of two branches.
- **Remote**: a copy in another place, usually called `origin`.
- **Pull request** (PR): a request to merge a branch, with a place to review it.

## Properties
### The history is a graph
Each commit points to its parents: one normally, two if it is a merge. It is a directed acyclic graph. The identifier of a commit is a hash of its content *and* of its parents, so changing an old commit changes the identifiers of all the later ones. That is why history already shared is not rewritten.

### Three places
| Place | Contains | Goes to the next with |
|---|---|---|
| Working folder | the files you edit | `git add` |
| Staging area | what will go in the next commit | `git commit` |
| Repository | the history | `git push` (to the remote) |

### Working in a team
1. Update the main branch: `git switch main && git pull`.
2. Create a branch: `git switch -c lapse-features`.
3. Make small commits, one idea in each, with a message that says *why*.
4. `git push -u origin lapse-features` and open a PR.
5. The automatic tests run ([[CI-CD for Machine Learning]]) and someone reviews it.
6. Merge and delete the branch.

Short branches produce fewer conflicts. A **conflict** appears when two branches change the same lines: Git marks both versions and a person decides.

### Undoing
| Situation | Command |
|---|---|
| Discard changes not yet committed | `git restore file` |
| Take a file out of staging | `git restore --staged file` |
| Undo a commit already shared | `git revert <commit>` (adds an opposite commit) |
| Remove local commits, not shared | `git reset` |

### What does not go in Git
- **Large data and models**: every version stays forever. Use storage with versions, and keep a reference in Git.
- **Passwords and keys**: deleting them in a later commit does not remove them from the history. If one is published, *change it*; that is the only sure remedy.
- **Notebook outputs**: they fill the comparisons with noise and may show data.

For machine learning, Git gives the code version. A complete run also needs the data version and the environment ([[MLflow Tracking]]).

## Examples
**The commit goes with the run.** Recording the identifier links each result to its code:
```python
import subprocess, mlflow

def git(*args):
    return subprocess.check_output(["git", *args], text=True).strip()

mlflow.set_tag("commit", git("rev-parse", "HEAD"))
mlflow.set_tag("dirty", bool(git("status", "--porcelain")))   # changes not committed?
```
If `dirty` is true, the commit does *not* describe the code that ran.

## See also
[[CI-CD for Machine Learning]], [[Python Project Structure]], [[MLflow Tracking]], [[Notebook to Script Conversion]], [[Coding Standards]]
