---
title: "LLM Observability"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 2 - GenAIOps"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "OpenTelemetry documentation"
tags: [mlops, genai, monitoring]
---
## Definition
**Observability** is being able to explain what a system did from what it recorded, without having to reproduce it. For applications with language models there are three kinds of record:

- **Trace**: the complete path of a request. It is a tree of **spans**, one for each operation (search, call to the model, tool), with start, duration, inputs and outputs.
- **Metrics**: numbers over time: latency, tokens, cost, errors.
- **Evaluations**: quality measured on a sample of real traffic ([[LLM Evaluation]]).

## Properties
### Latency has two parts
The answer is generated token by token. If $T_1$ is the time to the first token and $r$ the tokens per second after it, an answer of $n$ tokens takes about
$$
T\approx T_1+\frac{n-1}{r}.
$$
- $T_1$ grows with the length of the input. It is what the user perceives if the answer is shown as it is generated.
- The second part grows with the length of the *answer*. Asking for shorter answers is usually the most effective way to speed it up.

As in any service, percentiles are watched and not the average ([[Model Serving API]]).

### Cost
With $n_{in}$ and $n_{out}$ tokens and prices $c_{in}$ and $c_{out}$ (the output is usually more expensive), a call costs $n_{in}c_{in}+n_{out}c_{out}$.

An agent sends the whole conversation again at each step. If each step adds $a$ tokens to an initial context $s$, the input over $k$ steps is
$$
\sum_{i=0}^{k-1}(s+ia)=ks+a\,\frac{k(k-1)}2,
$$
which grows with the **square** of the number of steps. Remedies: summarise the history, limit the steps, and use the provider's cache for the part that does not change, which must be at the beginning.

The useful number is the cost per *resolved task*, and not per call: a cheap model that needs three attempts may be more expensive.

### What to record
Versions of the prompt, model and index; tokens; duration; tools called and their result; why it finished; the user's reaction. The texts may contain personal data: decide how long they are kept, who can see them, and what is hidden ([[Data Ethics and Privacy]]).

### Alarms
- Errors and limits of the provider.
- Cost per day and per user, with an automatic *limit* and not only a warning.
- Average steps per task: if it goes up, the agent is going round in circles.
- Rate of refusals or empty answers.
- Approval rate on the evaluated sample ([[Data Drift and Model Monitoring]]): questions change even if the model does not.

## Examples
**Trace** of a question that took 4.1 s:
```
answer_question                      4.1 s
├── embed_question                   0.1 s
├── search_documents                 0.2 s   (5 fragments)
├── model_call                       1.3 s   (asks for a tool)
├── tool: check_schedule             1.6 s   <- slow
└── model_call                       0.9 s   (final answer)
```
Changing the model would gain little: the largest single delay is the schedule query.

**Accumulated input.** With $s=2000$, $a=500$ and $k=10$: $20{,}000+500\cdot45=42{,}500$ tokens. With $k=20$: $40{,}000+500\cdot190=135{,}000$, more than three times as many for twice the steps.

## See also
[[GenAIOps]], [[LLM Evaluation]], [[Data Drift and Model Monitoring]], [[Model Serving API]], [[MLflow Tracking]], [[Model Dashboards]]
