---
title: "LLM Fine-Tuning"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 2 - GenAIOps"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Hu et al., LoRA: Low-Rank Adaptation of Large Language Models (ICLR 2022); Rafailov et al., Direct Preference Optimization (NeurIPS 2023)"
tags: [mlops, genai, fine-tuning]
---
## Definition
**Fine-tuning** continues the training of a language model already trained, with examples of your own task, so that it adopts a behaviour. The usual forms are:

- **Supervised (SFT)**: pairs of input and ideal answer. The loss is the [[Cross-Entropy Loss]] over the tokens of the answer.
- **By preferences (DPO, RLHF)**: pairs of answers, one better than the other. For what is easier to compare than to write.
- **Distillation**: a small model learns from the answers of a large one, to spend less.

## Properties
### When it is worth it
| Problem | Better |
|---|---|
| Knowledge is missing, or it changes often | context (RAG) |
| The instructions are not clear | rewrite them and add examples |
| A constant style or format that instructions do not achieve | fine-tuning |
| The same simple task millions of times | fine-tuning of a small model |

It teaches *how to answer* better than *what facts are true*. Facts learned this way cannot be cited, are difficult to update, and may encourage inventing.

### LoRA
Training all the parameters needs a lot of memory. **LoRA** freezes each weight matrix $W\in\mathbb R^{d\times k}$ and learns a correction of low rank:
$$
W'=W+\frac\alpha r\,BA,\qquad B\in\mathbb R^{d\times r},\ A\in\mathbb R^{r\times k},\ r\ll\min(d,k).
$$
- Parameters: $r(d+k)$ instead of $dk$. With $d=k=4096$ and $r=8$, there are 65,536 instead of 16.8 million, 0.39%.
- $B$ starts at zero, so the first step begins exactly from the original model.
- $BA$ has rank at most $r$ ([[Singular Value Decomposition]]). The assumption is that adapting to a task needs few directions.
- After training, $W'$ can be computed once, with no extra cost in use. Or $W$ can be shared between many tasks, each with its own $A$ and $B$.

**QLoRA** also stores the frozen $W$ with 4 bits per number.

### The data decide the result
- A few hundred consistent and reviewed examples are worth more than thousands of irregular ones. The model learns the errors too.
- Include cases where it must refuse or ask.
- Separate an evaluation set *before* starting, with no repeated or nearly equal cases.
- Do not include personal data: the model can repeat it.

### Risks
- **Forgetting**: it improves in the task and gets worse in others. Evaluate general ability too, and safety, which can weaken even with harmless data.
- **Overfitting**: stop when the validation loss goes up ([[Regularization]]).
- **Maintenance**: when a new base model appears, the work must be repeated. Compare first with the new model *without* fine-tuning.

## Examples
One line of the training file for the gym assistant:
```json
{"messages": [
  {"role": "system", "content": "Classify the message: schedule, payment, cancellation or other."},
  {"role": "user", "content": "I was charged twice in March"},
  {"role": "assistant", "content": "payment"}
]}
```
**Does it pay off?** The large model costs 0.60 per 1000 messages and a fine-tuned small one, 0.06. If preparing the data and training costs 400, it is recovered after $400/0.54\approx741$ thousand messages. With 20,000 a month that takes 3 years, and it is not worth it. With a million a month it takes 3 weeks. (Illustrative prices.)

## See also
[[GenAIOps]], [[LLM Evaluation]], [[Transformer]], [[Cross-Entropy Loss]], [[Singular Value Decomposition]], [[Regularization]]
