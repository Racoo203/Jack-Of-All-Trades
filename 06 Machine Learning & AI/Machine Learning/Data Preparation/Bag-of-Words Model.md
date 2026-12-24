---
title: "Bag-of-Words Model"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "MA2014"
course_name: "Reasoning and Uncertainty Methods"
course_unit: "Modulo 1 - Incertidumbre"
unit: "Data Preparation"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2014 Actividad PBL 1 spec (bag_of_words function); Manning, Raghavan and Schutze, Introduction to Information Retrieval ch. 6"
tags: [reasoning-uncertainty, text-representation, feature-engineering]
---
## Definition
The **bag-of-words model** represents a document by which words it contains and how often, ignoring grammar and word order. Fix a **vocabulary** $V=\{w_1,\dots,w_{\lvert V\rvert}\}$ built from the training corpus. A document $d$ becomes the vector
$$
x(d)=\big(\text{count}(w_1,d),\dots,\text{count}(w_{\lvert V\rvert},d)\big)\in\mathbb N^{\lvert V\rvert}
$$
(**count** representation), or $x_j=\mathbb 1[w_j\in d]$ (**binary** or set-of-words representation). A corpus of $N$ documents becomes an $N\times\lvert V\rvert$ document-term matrix.

## Properties
### Building the vocabulary
The usual pipeline is: lower-case, strip punctuation and numbers, split into tokens, optionally drop **stop words** ("the", "de", "y") and reduce words to a stem or lemma, then keep the words that appear in the training set (often only those above a minimum frequency). Words unseen in training are dropped or mapped to one "unknown" token at prediction time. Each choice trades vocabulary size against information.

### Sparsity and size
Vocabularies have $10^4$ to $10^6$ words while a document uses a few hundred, so the vectors are almost all zeros. They are stored as sparse matrices; a dense matrix would not fit in memory.

### What is lost
Order is gone: "dog bites man" and "man bites dog" get the same vector. **n-grams** (pairs or triples of consecutive words as extra vocabulary entries) recover local order at the cost of a much larger vocabulary.

### Weighting
Raw counts over-weight frequent but uninformative words. TF-IDF multiplies the term frequency by $\log(N/\text{df}_j)$, where $\text{df}_j$ is the number of documents containing $w_j$, so words that occur everywhere get weight near 0.

### Probabilistic reading
Under the multinomial model, a document of class $c$ is a sequence of independent draws from a class-specific distribution over $V$, so the count vector is a sufficient summary and
$$
P(d\mid c)\propto\prod_{j}P(w_j\mid c)^{x_j}.
$$
This is the likelihood the [[Naive Bayes Classifier]] uses for text.

## Examples
Training messages "win money now" (spam) and "meeting now" (ham) give the vocabulary $V=(\text{meeting},\text{money},\text{now},\text{win})$. The new message "win win now" becomes the count vector $(0,0,1,2)$ and the binary vector $(0,0,1,1)$.

```python
from collections import Counter
import re

def bag_of_words(text, vocab):
    tokens = re.findall(r"[a-záéíóúñ]+", text.lower())
    counts = Counter(t for t in tokens if t in vocab)
    return [counts[w] for w in vocab]
```

## See also
[[Naive Bayes Classifier]], [[Feature Engineering]], [[Multinomial distribution]], [[Categorical Encoding]], [[Textual Sentiment Analysis]]
