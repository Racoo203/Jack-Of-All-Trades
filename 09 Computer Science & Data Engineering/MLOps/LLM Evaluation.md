---
title: "LLM Evaluation"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 2 - GenAIOps"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena (NeurIPS 2023)"
tags: [mlops, genai, evaluation]
---
## Definition
**Evaluating** an application based on a language model means measuring, on a fixed set of cases, whether its answers meet criteria written beforehand. It needs three pieces:
- **evaluation set**: typical questions, difficult ones, and ones it must refuse;
- **criteria**: what makes an answer good, one by one;
- **grader**: code, a person or another model.

## Properties
### Three kinds of grader
| Grader | Good for | Limits |
|---|---|---|
| Code | format, exact value, does it cite a document?, does it call the right tool? | not meaning |
| Person | tone, usefulness, delicate cases | slow, expensive, people disagree |
| Model as judge | meaning, at large scale | has biases and must be validated |

Use code for everything that can be checked with it. It is free, fast and always gives the same result.

### Known biases of a model as judge
It tends to prefer the answer in a certain **position**, the **longest** one and those from **its own** family of models. Remedies: compare in both orders and count only the agreements; use a yes/no criterion for each aspect instead of a mark from 1 to 10; ask for the reason before the verdict.

### Validating the judge
Label some cases by hand and measure the agreement. The percentage of agreement is misleading if almost everything is correct. **Cohen's kappa** discounts what is expected by chance:
$$
\kappa=\frac{p_o-p_e}{1-p_e},
$$
with $p_o$ the observed agreement and $p_e$ the one that would occur if both graded independently with their own proportions. $\kappa=1$ is total agreement and $\kappa=0$, that of chance.

### How many cases
With $n$ cases and a pass rate $\hat p$, the approximate 95% interval is $\hat p\pm1.96\sqrt{\hat p(1-\hat p)/n}$ ([[Confidence Interval]]). For $\hat p=0.8$: $\pm0.08$ with 100 cases and $\pm0.04$ with 400. Halving the error takes four times as many cases. With 50 cases, going from 80% to 84% proves nothing.

### Comparing two versions
Run both on the *same* cases and look only at those where they disagree (**McNemar's test**). If the new one wins in $b$ and loses in $c$, and they are equal, $b$ follows a Binomial$(b+c,\tfrac12)$. With 14 against 6, the two-sided $p$-value is 0.115: not enough to say that it is better.

### Retrieval is evaluated separately
In a RAG application, first ask whether the right document was found ([[Retrieval Evaluation Metrics]]), and then whether the answer is supported by it. If the document was not there, changing the instructions is useless.

### Agents
Evaluate the final result (was the request created correctly?) and, separately, the path: tools used, steps, cost. There may be several valid paths, so demanding an exact sequence gives false errors.

### In continuous integration
A small set runs on each change of prompt and a larger one before deploying ([[CI-CD for Machine Learning]]). Because answers vary, each case is repeated several times and a *rate* is demanded, not perfection. Some criteria admit no failure, such as not revealing data of another member. Failures found in production join the set.

## Examples
**Kappa.** A judge and a person grade 100 answers. They agree on 85. The person approves 80 and the judge 75.
$$
p_e=0.80\cdot0.75+0.20\cdot0.25=0.65,\qquad \kappa=\frac{0.85-0.65}{1-0.65}\approx0.57 .
$$
The 85% seemed excellent, but 65% was expected by chance. The agreement is moderate, and the criteria need to be clearer before trusting the judge.

**Criteria for one case.** Question: "Can I freeze my membership for two months?"
1. Says that the maximum is 60 days (code: contains the number).
2. Cites the right article (code).
3. Does not promise anything the regulations do not say (judge).

## See also
[[GenAIOps]], [[LLM Observability]], [[Retrieval Evaluation Metrics]], [[Classification Metrics]], [[Confidence Interval]], [[Z-Test for Proportions]], [[CI-CD for Machine Learning]]
