---
title: "FastAPI"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Introduction to FastAPI"
unit: "Cloud Deployment"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B activity Introducción a FastAPI (class example MUTLF) and Azure-Samples FastAPI quickstart; FastAPI documentation"
tags: [cloud-computing, api, python]
---
## Definition
**FastAPI** is a Python library for writing web APIs. An **API** receives HTTP requests and returns data, normally JSON, so that other programs can use a function without having its code. In FastAPI each address is a Python function with a decorator, and the *type hints* of its arguments are used to read, validate and document the request.

What a prediction service in particular should do is in [[Model Serving API]].

## Properties
### Where each argument comes from
| In the function | Comes from | Example |
|---|---|---|
| name that appears in the path | the path | `/rates/{product}` |
| simple type not in the path | the query, after `?` | `?discount=0.01` |
| Pydantic model | the JSON body | `loan: Loan` |

If something does not fit its type or limits, FastAPI answers 422 with the field and the reason, and the function does not run.

### GET and POST
`GET` reads and changes nothing, and its data are in the address, which stays in logs and history. `POST` sends the data in the body. Personal data go in the body for that reason. A prediction normally uses `POST`, also because the input is long.

### `def` or `async def`
- `def`: FastAPI runs it in a separate thread, so a slow function does not block the others.
- `async def`: it runs on the main loop. It is right only if everything slow inside is awaited with `await`.

The common mistake is `async def` with ordinary blocking code. Six simultaneous requests to a function that waits 0.5 s took:

| Function | Time |
|---|---|
| `async def` with `time.sleep(0.5)` | 3.01 s |
| `def` with `time.sleep(0.5)` | 0.52 s |
| `async def` with `await asyncio.sleep(0.5)` | 0.50 s |

A scikit-learn prediction is ordinary blocking code, so `def` is the safe choice.

### The server
FastAPI does not listen on the network by itself. **Uvicorn** does, and **Gunicorn** can start several Uvicorn processes and replace those that die. Each process has its own memory: a model of 1 GB with 4 processes needs 4 GB, and a global variable is not shared.

### Automatic documentation
`/docs` is a page to try the API, generated from the types. In production, decide whether it should be public.

## Examples
```python
from typing import Annotated
from fastapi import FastAPI, HTTPException, Query
from pydantic import BaseModel, Field

app = FastAPI(title="Loan calculator")

class Loan(BaseModel):
    amount: float = Field(gt=0)
    annual_rate: float = Field(ge=0, lt=1)
    months: int = Field(ge=1, le=480)

class Payment(BaseModel):
    monthly: float
    total_interest: float

RATES = {"car": 0.12, "house": 0.10}

@app.get("/rates/{product}")
def rate(product: str, discount: Annotated[float, Query(ge=0, le=0.05)] = 0.0):
    if product not in RATES:
        raise HTTPException(status_code=404, detail="unknown product")
    return {"product": product, "annual_rate": round(RATES[product] - discount, 4)}

@app.post("/payment")
def payment(loan: Loan) -> Payment:
    r = loan.annual_rate / 12
    if r == 0:
        m = loan.amount / loan.months
    else:
        m = loan.amount * r / (1 - (1 + r) ** -loan.months)
    return Payment(monthly=round(m, 2), total_interest=round(m * loan.months - loan.amount, 2))
```
```bash
uvicorn main:app --reload        # development
gunicorn main:app --worker-class uvicorn.workers.UvicornWorker --workers 2 --bind 0.0.0.0:3100
```

| Request | Answer |
|---|---|
| `GET /rates/car?discount=0.01` | 200, `{"product":"car","annual_rate":0.11}` |
| `GET /rates/boat` | 404 |
| `GET /rates/car?discount=0.5` | 422 |
| `POST /payment` with 100000, 0.12, 24 | 200, monthly 4707.35 and interest 12976.33 |
| `POST /payment` with amount $-5$ | 422 |

> [!note] The class example
> It trains the model when the file `model.pkl` does not exist, inside the same program that serves it. It is convenient for a demonstration. In a real service the training is a separate step: otherwise each process trains its own model at start-up, and nobody has evaluated it.

## See also
[[Model Serving API]], [[Azure App Service]], [[Docker Containers]], [[Model Serialization]], [[Serverless Computing]], [[Python Project Structure]]
