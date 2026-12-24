---
title: "Alternative Data"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 6 - Unstructured and Semi-Structured Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 6 slides"
tags: [big-data-in-finance, financial-markets, alternative-data, data]
---
## Definition
**Alternative data** are data used for investment decisions that do not come from the traditional sources (prices, company accounts, official statistics). They are often unstructured and are usually collected for another purpose.

## Properties
### Main types
| Type | Example | What it may indicate |
|---|---|---|
| Text | social media, news, earnings calls, CEO speeches | [[Investor Sentiment]] |
| Search and web traffic | Google search volume, site visits | [[Information Demand]], sales |
| Satellite images | cars in car parks, shadows on oil tanks | sales, oil inventories |
| Transactions | card payments | revenue before it is reported |
| Job postings | number and type of vacancies | growth plans |

### Assessing a data set
1. **Is it new information**, or already in the price?
2. **How long is the history?** A few years contain few independent market conditions.
3. **Was it available at the time?** Vendors sometimes backfill or revise, which creates look-ahead bias.
4. **Is the coverage stable?** A change in the panel of users looks like a change in the economy.
5. **Is it legal?** Privacy law, website terms and inside-information rules apply ([[Data Ethics and Privacy]]).
6. **Does it pay?** The gain must cover the price of the data and the [[Transaction costs]].

### The "dark side"
The course lists concerns about fairness. Premium data and fast technology are available to large funds and not to individuals. If data favour a few, markets may become more accurate ([[Price Discovery]]) but also less equal, and small investors may leave. A second concern is manipulation: posts can be written in order to mislead the algorithms that read them.

## Examples
Counting cars in a retailer's car parks from satellite images before the quarterly report gives an estimate of sales. If car counts rise 4% while analysts expect flat sales, the fund buys before the announcement. The position loses if customers visited more but spent less, so the signal must be calibrated on past quarters.

## See also
[[Big Data]], [[Information Demand]], [[Investor Sentiment]], [[Web Scraping]], [[Alpha signal]], [[Types of Data]]
