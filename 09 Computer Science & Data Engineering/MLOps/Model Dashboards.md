---
title: "Model Dashboards"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Dashboards"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Streamlit documentation"
tags: [mlops, dashboards]
---
## Definition
A **dashboard** is a page that shows the state of something so that a person can decide. In machine learning there are three kinds, with different readers:

| Kind | Reader | Question |
|---|---|---|
| Of predictions | who acts on them | what do I do today? |
| Of the model | data team | is it still working? ([[Data Drift and Model Monitoring]]) |
| Of the business | management | is it worth it? |

One dashboard for all three serves none of them well.

## Properties
### Design starts from the decision
1. Write the decision and who makes it.
2. Show first the number that changes the decision, with something to compare it to: a target, last week, a baseline.
3. Leave the details below, for those who ask why.
4. Say **when the data was updated**. An old number that looks current is worse than none.

A useful test for each chart: *what would I do differently if it went up?* If nothing, it is not needed.

### Showing predictions
- Show the probability or the interval, not only the label.
- Show the threshold and the cost behind it ([[Machine Learning Problem Definition]]).
- An explanation of the model describes the model, not the causes ([[Responsible AI Dashboard]]).

### How Streamlit works
**Streamlit** turns a Python script into a web page. *Each time the user touches something, the whole script runs again from top to bottom.* Three consequences:
- Loading data or models needs a cache: `@st.cache_data` for data (each user receives a copy) and `@st.cache_resource` for shared objects such as models or connections.
- Variables are lost between runs, except those in `st.session_state`.
- With heavy calculations or many users it is slow. It is good for prototypes and internal tools.

Alternatives: Dash gives more control over what is recalculated; Power BI or Tableau suit data already in tables and users who do not program.

### Compute beforehand
The page should read results, not produce them. If a batch job writes the scores ([[Real-time vs Batch Deployment]]), the page opens quickly and everyone sees the same numbers.

## Examples
```python
import pandas as pd
import streamlit as st

@st.cache_data(ttl=3600)
def load_scores():
    return pd.read_parquet("scores.parquet")    # written by the weekly batch job

st.title("Members to call this week")
scores = load_scores()

cost_call = st.sidebar.number_input("Cost of a call", 1, 100, 10)
cost_loss = st.sidebar.number_input("Cost of losing a member", 1, 1000, 90)
threshold = cost_call / (cost_call + cost_loss)

to_call = scores[scores["p_cancel"] > threshold].sort_values("p_cancel", ascending=False)
st.metric("Members above the threshold", len(to_call))
st.dataframe(to_call)
st.caption(f"Threshold {threshold:.2f}. Scores computed on {scores['scored_on'].max()}.")
```
Run it with `streamlit run dash.py`. With costs 10 and 90 the threshold is 0.10. The reader can change the costs, which they know, and not the threshold, which they would have to guess.

## See also
[[Model Serving API]], [[Responsible AI Dashboard]], [[Data Drift and Model Monitoring]], [[Real-time vs Batch Deployment]], [[Pandas DataFrames]]
