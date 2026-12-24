---
title: "Model Serving API"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Deployment"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "FastAPI documentation"
tags: [mlops, deployment]
---
## Definition
A **serving API** puts a model behind a web address: a program sends the data in a request and receives the prediction in the response. It is the usual form of real-time deployment ([[Real-time vs Batch Deployment]]).

A minimal service has:
- `POST /predict`: receives the features and returns the prediction;
- `GET /health`: says whether it is ready, for whoever supervises it.

## Properties
### What the service must do
1. **Load the model once**, at start-up. Loading it in each request multiplies the latency.
2. **Validate the input.** A negative age must give an error, not a prediction. Models do not complain: they return a number for anything.
3. **Compute the features with the training code.**
4. **Return the model version** with each prediction, to be able to explain it later.
5. **Record** input, output, version and time, respecting privacy ([[Data Ethics and Privacy]]). Monitoring depends on it.

### Codes that matter
| Code | Meaning | Who has to act |
|---|---|---|
| 200 | correct | |
| 422 | the data are not valid | the caller |
| 500 | the service failed | you |
| 503 | not ready or overloaded | wait and retry |

### Latency is a distribution
The average hides the slow cases, so percentiles are reported: p50, p95, p99. The tail matters more than it seems: if a page needs 10 independent calls and each one is slow 1% of the time, the page is slow with probability
$$
1-0.99^{10}\approx9.6\% .
$$

### How many copies
By [[Little's Law]], the average number of requests in progress is $L=\lambda W$. With $\lambda=200$ per second and $W=0.05$ s, $L=10$: at least 10 requests are being served at a time. Running with exactly that capacity makes the wait grow without limit ([[Queueing System]]), so capacity is left over: at 70% utilisation, $10/0.7\approx15$ workers.

For that it helps that the service is **stateless**: if it remembers nothing between requests, any copy can answer any of them.

## Examples
```python
from contextlib import asynccontextmanager
import joblib
import pandas as pd
from fastapi import FastAPI
from pydantic import BaseModel, Field

class Member(BaseModel):
    visits: int = Field(ge=0)
    tenure_days: int = Field(ge=0)
    age: int = Field(ge=14, le=110)

state = {}

@asynccontextmanager
async def lifespan(app):
    state["model"] = joblib.load("model.joblib")    # once, at start-up
    yield

app = FastAPI(lifespan=lifespan)

@app.get("/health")
def health():
    return {"ready": "model" in state}

@app.post("/predict")
def predict(m: Member):
    row = pd.DataFrame([m.model_dump()])
    p = float(state["model"].predict_proba(row)[0, 1])
    return {"p_cancel": round(p, 4), "model_version": "3"}
```
Sending `{"visits": 2, "tenure_days": 90, "age": 31}` returns a probability. With `"visits": -2` the answer is 422 and the model is never called. FastAPI also publishes the documentation at `/docs`.

Only load `joblib` or `pickle` files that you trust: opening one can execute code.

## See also
[[Docker Containers]], [[Real-time vs Batch Deployment]], [[Model Deployment Strategies]], [[Model Registry]], [[Model Dashboards]], [[Little's Law]], [[FastAPI]], [[Model Serialization]], [[Azure ML Web Service Deployment]]
