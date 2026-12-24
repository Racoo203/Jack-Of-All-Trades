---
title: "Serverless Computing"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Azure Functions"
unit: "Cloud Deployment"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud Computing module page (Azure Functions); Microsoft Learn, Azure Functions hosting options"
tags: [cloud-computing, azure, serverless]
---
## Definition
In **serverless computing** you deliver a function and the event that starts it. The provider creates machines when events arrive and removes them when there are none. There are servers, but nobody has to choose or maintain them. In Azure it is **Azure Functions**; in AWS, Lambda.

- **Trigger**: the event. An HTTP request, a new file, a message in a queue, a time of day. Each function has exactly one.
- **Binding**: a declared connection for reading or writing data, which saves the connection code.

## Properties
### Differences with a normal service
| | Web service on a plan | Function |
|---|---|---|
| Unit | application | function |
| With no traffic | costs the same | can go down to zero |
| Growth | rules you write | automatic, by event |
| State in memory | possible, not advisable | cannot be relied on |
| Duration | without a limit | limited, depending on the plan |

### Cold start
If there was no machine ready, the first request waits while one starts and the libraries load. With a heavy library or a large model it can be several seconds. Remedies: fewer dependencies, instances always ready (which are paid), or a normal service.

<!-- ADDED: canonical, not in source notes -->
The fraction of slow requests can be estimated. If requests arrive as a [[Poisson Process]] with rate $\lambda$, and an instance is removed after a time $\tau$ without use, a request finds no instance with probability
$$
P(\text{gap}>\tau)=e^{-\lambda\tau}
$$
(ignoring how long each request lasts). A service with little traffic is slow almost always, and one with a lot, almost never.

### Limits in Azure
| Plan | Default | Maximum | Goes to zero |
|---|---|---|---|
| Consumption (old) | 5 min | 10 min | yes |
| Flex Consumption | 30 min | no fixed limit | yes |
| Premium | 30 min | no fixed limit | no |

An HTTP request has another limit in all plans: it must answer in 230 seconds. For something longer, answer immediately with a job number and let the client ask for the result. New applications should use Flex Consumption: the Linux version of the old plan is being retired in September 2028.

### Events can repeat
Queues and files normally guarantee *at least once*: after a failure, the same event can arrive twice. The function must give the same result if repeated. Writing to a name that depends on the event does; adding a row does not.

### When it fits
Good: short tasks, irregular traffic, reacting to events, joining services. Bad: long training, constant high traffic (a fixed plan is cheaper, see [[Cloud Cost Management]]), very low latency always.

## Examples
Each time a file arrives in `sales/raw/`, write a copy without empty lines in `sales/clean/`. The function was loaded with the library, but not deployed:

```python
import azure.functions as func

app = func.FunctionApp()

@app.blob_trigger(arg_name="blob", path="sales/raw/{name}", connection="SalesStorage")
@app.blob_output(arg_name="out", path="sales/clean/{name}", connection="SalesStorage")
def clean(blob: func.InputStream, out: func.Out[str]):
    lines = blob.read().decode("utf-8").splitlines()
    out.set("\n".join(line for line in lines if line.strip()))
```

The output has the same name as the input, so repeating the event leaves the same file. If it wrote to the folder it watches, each output would start the function again, without end.

**Cold start.** With $\lambda=2$ requests per hour and $\tau=10$ minutes, $e^{-1/3}\approx72\%$ of the requests are slow. With 60 per hour, $e^{-10}\approx0.005\%$.

## See also
[[Cloud Service Models]], [[Azure Logic Apps]], [[Azure App Service]], [[Object Storage]], [[Cloud Cost Management]], [[Cloud Scalability]], [[Poisson Process]]
