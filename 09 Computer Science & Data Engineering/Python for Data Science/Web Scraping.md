---
title: "Web Scraping"
domain: "Computer Science & Data Engineering"
course: "Python for Data Science"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 10 - Programming Principles for Big Data"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lectures 6 and 10 slides and notebooks; Beautiful Soup and Requests documentation"
tags: [big-data-in-finance, python-data-science, web-scraping, data-collection]
---
## Definition
**Web scraping** is the automatic collection of data from web pages: a program requests a page, reads its HTML and extracts the parts of interest into a structured table.

## Properties
### Steps
1. Find the page and check that collecting from it is allowed.
2. Send an HTTP request, and check the status code (200 means success).
3. Parse the HTML into a tree and select elements by tag, class or identifier.
4. Clean and store the data, with the date of collection.
5. Repeat on a schedule, slowly.

### Scraping or API
| | HTML scraping | API |
|---|---|---|
| Format | HTML designed for people | JSON or CSV designed for programs |
| Stability | breaks when the page changes | documented and versioned |
| Permission | depends on terms of use | granted with a key and limits |

If an API exists, use it. The course notebooks show both: headlines from the `h3` tags of a finance page, and a list of most active shares from a JSON address. That JSON address is not a documented public API and can change or be blocked at any time.

### Pages built by JavaScript
`requests` receives the HTML sent by the server. If the content is loaded later by JavaScript, it is not there. One then needs the data address that the page itself calls, or a browser controlled by a program.

### Doing it properly
- Read `robots.txt` and the terms of use. The notebook sends a header that imitates a browser. This can avoid a refusal, but it does not give permission.
- Limit the speed, and stop after repeated errors.
- Do not collect personal data without a legal basis ([[Data Ethics and Privacy]]).
- For research on prices, save the time at which the text was *available*, to avoid look-ahead bias.

## Examples
Extracting headlines, here from a fixed string so that the code runs without a connection:
```python
from bs4 import BeautifulSoup
import pandas as pd

html = """
<h3 class="news">Shares rise after results</h3>
<h3 class="ad">Subscribe now</h3>
<h3 class="news"> Oil price falls </h3>
"""
# With a real page: html = requests.get(url, timeout=10).text
soup = BeautifulSoup(html, "html.parser")
rows = [h.get_text(strip=True) for h in soup.select("h3.news")]
df = pd.DataFrame({"headline": rows})
print(df["headline"].tolist())
```
Output: `['Shares rise after results', 'Oil price falls']`. Selecting every `h3`, as in the notebook, would also return the advertisement.

## See also
[[Textual Sentiment Analysis]], [[Pandas DataFrames]], [[Types of Data]], [[Alternative Data]], [[Data Ethics and Privacy]]
