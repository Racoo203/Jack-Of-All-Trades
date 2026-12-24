---
title: "Textual Sentiment Analysis"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 10 - Programming Principles for Big Data"
unit: "Data Preparation"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lectures 6 and 10 slides and notebooks; Loughran and McDonald (2011), When is a liability not a liability?; Chen, De, Hu and Hwang (2014), Wisdom of crowds"
tags: [big-data-in-finance, data-preparation, sentiment, natural-language-processing]
---
## Definition
**Textual sentiment analysis** assigns a score or a class (positive, neutral, negative) to a text according to the opinion it expresses. It is one of the main uses of natural language processing (NLP) in finance.

## Properties
### Steps
1. **Collect** the text ([[Web Scraping]], an API, transcripts of speech).
2. **Tokenise**: split into words or word pieces, in lower case.
3. **Clean**: remove very common words ("the", "is") and reduce words to a base form ("rising" to "rise"). Negations such as "not" must be kept.
4. **Represent** as numbers: counts ([[Bag-of-Words Model]]) or [[Embeddings]] such as Word2Vec.
5. **Score**, with a dictionary or a trained classifier.
6. **Aggregate** by company and day, and relate to returns.

### Dictionary method
Count words from a fixed list. With the negative list used by Chen and co-authors on Seeking Alpha articles,
$$\text{NegativeShare}=\frac{\text{number of negative words}}{\text{total number of words}}.$$
A net version is $(N_+-N_-)/(N_++N_-)$.

**The dictionary must fit the field.** Loughran and McDonald found that almost three quarters of the words counted as negative by a widely used general dictionary are not negative in company reports: *tax*, *cost*, *liability*, *capital*, *foreign*. They built word lists for finance.

### Classifiers
With labelled examples one can train a [[Naive Bayes Classifier]] or [[Logistic Regression]] on word counts, or fine-tune a language model based on the [[Transformer]]. They handle context better but need labels, and are harder to explain.

### Typical errors
Negation ("not a loss"), sarcasm, comparisons ("less bad than expected"), and texts about several companies.

> [!warning] General-purpose tools on headlines
> The course notebook scores news headlines with TextBlob, whose polarity in $[-1,1]$ is based on a general lexicon, and labels them positive above $0.1$ and negative below $-0.1$. Financial phrases without adjectives ("shares plunge") may get a score of zero, so check a sample by hand before using it.

## Examples
Headline: "Company warns of losses as demand weakens, but debt falls". The tokens are *company, warns, of, losses, as, demand, weakens, but, debt, falls*: 10 words. With a finance list that contains *warns*, *losses* and *weakens*, the negative share is $3/10=0.3$. A list that also counts *debt* and *falls* as negative would give $0.5$, although "debt falls" is good news.

## See also
[[Investor Sentiment]], [[Bag-of-Words Model]], [[Embeddings]], [[Naive Bayes Classifier]], [[Web Scraping]], [[Transformer]]
