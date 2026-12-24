---
title: "GenAIOps"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 2 - GenAIOps"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [mlops, genai]
---
## Definition
**GenAIOps** (also LLMOps) is the practice of building and operating applications based on generative models: assistants, document search, agents. It keeps the cycle of MLOps (version, evaluate, deploy, monitor) and changes the object it is applied to.

| | Classical MLOps | GenAIOps |
|---|---|---|
| The model | you train it | usually someone else's, through an API |
| What you change | data, variables, hyperparameters | instructions, context, tools, choice of model |
| Output | a number or a class | free text, different each time |
| Evaluation | one metric against the truth | several criteria, often without a single answer |
| Main cost | training | each use, by tokens |

## Properties
### The parts of an application
- **Prompt**: instructions, examples and format of the answer.
- **Context**: documents found for each question. This is *retrieval-augmented generation* (RAG), based on [[Embeddings]] and [[Approximate Nearest Neighbor Search]].
- **Tools**: functions that the model can ask to run. An **agent** is a loop: the model chooses a tool, receives the result and decides the next step ([[Rational Agent]]).
- **Model** and its parameters.

All of them change the behaviour, so all of them have a version. A prompt edited directly in production is a deployment without tests.

### Versioning prompts
1. The prompt is in a file in Git, separate from the code, with variables for what changes.
2. A change goes through a PR and through the evaluation set ([[LLM Evaluation]]).
3. Each answer is recorded with the version of the prompt, of the model and of the index of documents.
4. The model is fixed to a dated version when the provider allows it: a general name can start pointing to another model.

### Order of solutions
From the cheapest to the most expensive to maintain:
1. improve the instructions and add examples;
2. add context (RAG), if *knowledge* is missing;
3. divide the task or add tools;
4. [[LLM Fine-Tuning]], if a *behaviour* cannot be achieved with instructions.

Go to the next one only if the evaluation shows that the current one is not enough.

### Risks of its own
- **Invented answers**: ask it to answer only from the documents and to cite them, and check it.
- **Prompt injection**: a document or a web page may contain instructions, and the model does not reliably tell data from orders. Do not trust another instruction to prevent it: limit what the tools can do, and ask for confirmation before anything irreversible.
- **Leaks**: what is sent to the provider leaves your systems ([[Data Ethics and Privacy]]).
- **Agents that do not stop**: set a maximum of steps and of spending.

### Errors accumulate
If an agent needs $k$ steps and each one is right with probability $p$, independently and with no way to correct, it finishes correctly with probability $p^k$. With $p=0.95$ and $k=10$ that is 0.60. Fewer steps, or a check that allows retrying, help more than small improvements in each one.

## Examples
A gym assistant that answers about schedules and cancellations.
- `prompts/answer.md`, version 7, with the variables `{documents}` and `{question}`.
- Context: the regulations, divided into fragments and indexed.
- Tools: `check_schedule` (read only). *Cancelling* is not a tool: the assistant prepares the request and a person confirms it.
- Each answer stores: prompt 7, model with its date, index of March 1, fragments used, tokens and time.

If someone complains about an answer, these data allow reproducing it approximately and adding it to the evaluation set.

## See also
[[LLM Evaluation]], [[LLM Observability]], [[LLM Fine-Tuning]], [[Embeddings]], [[Transformer]], [[Rational Agent]], [[Git and GitHub Workflow]], [[Copyright and Training Data]]
