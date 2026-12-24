---
subject: Final Semester Data Science Modules
type: MOC
course_code: MA3001B
domain: multiple
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - final-semester
  - data-science
---
## Where the notes live

The vault is filed by concept, not by course. Every note from this course carries `course_code: MA3001B` in its frontmatter (plus `course_name`, and `course_unit` where the course had chapters), so this page is the course index. Concept folders holding its notes:

- `09 Computer Science & Data Engineering/Data Structures and Algorithms/` (19 coded notes + 3 from the Models module; [[Stack]], [[Queue]], [[Binary Heap]] and [[Binary Search Tree]] are general-knowledge notes without a course code)
- Models and TDA module: `06/Deep Learning/`, `06/Machine Learning/Clustering/`, `03/Time Series Analysis/`, `02/Statistical Inference/`, `01/Topological Data Analysis/`, `02/Multivariate Statistics/Dimension Reduction/`, `01/Linear Algebra/Eigen Theory/` (see [[MOC - Models and Topological Data Analysis]])

```base
views:
  - type: table
    name: "MA3001B notes"
    filters:
      and:
        - 'note.course_code == "MA3001B"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.unit
      - note.status
      - note.course_unit
```

> **Placeholder title.** Rename this file and set `course_code` once the official course name/code is confirmed — every note links to modules, not to this file's name, so renaming is safe.

## Concept narrative

The final BSc semester is organised as a set of review and applied modules rather than one subject. They are **not** filed in a single folder: each module's concepts live in the domain they belong to, so a concept seen here and in an earlier course still has exactly one note (the vault's domain-not-degree rule). This MOC is the class-level index that stitches them together.

Two modules are *reviews* of material already in the vault, so they extend existing courses instead of creating new ones. The other five are new territory and live in `09 Computer Science & Data Engineering`.

## Module map

| Module | Notes live in | Status |
|---|---|---|
| Topological Data Analysis Review | `01 Mathematical Foundations/Topology/`, `Algebraic Topology/`, `Topological Data Analysis/` — see [[MOC - Geometry and Topology for Data Science]] | 38 notes from MA2007B; the review (TDA half of Modelos y TDA) added 13 notes and extended 6 on 2026-12-18; see [[MOC - Models and Topological Data Analysis]] |
| Machine Learning Models Review (Modelos y TDA) | `06/Deep Learning/`, `06/Machine Learning/Clustering/`, `03/Time Series Analysis/`, `02/Statistical Inference/`, `09/Data Structures and Algorithms/`; see [[MOC - Models and Topological Data Analysis]] | Done 2026-12-18. Models half: 21 new or filled notes + 4 extended. TDA half: 13 new + 6 extended |
| Data Structures and Algorithms | `09 Computer Science & Data Engineering/Data Structures and Algorithms/` | Done 2026-12-23: every note drafted, 5 new |
| Databases & SQL | `09 Computer Science & Data Engineering/Databases & SQL/`, `Software Engineering/` | Done 2026-12-23: 20 taught notes and 3 extra, see [[MOC - Databases & SQL]] |
| Cloud Computing | `09 Computer Science & Data Engineering/Cloud Computing/`, `06/Machine Learning/Federated Learning/` | Done 2026-12-24: 21 new notes, see [[MOC - Cloud Computing]] |
| MLOps (MLflow, Optuna, Kedro, GitHub, Docker) | `09 Computer Science & Data Engineering/MLOps/` | Done 2026-12-23: 30 notes, 16 of them new, see [[MOC - Machine Learning Operations]] |
| Data Governance & Business Case | `09 Computer Science & Data Engineering/Data Governance & Business Case/`, `08 Cybersecurity/Information Security/`, `06/Machine Learning/Model Evaluation/` | Done 2026-12-24: 19 new notes, see [[MOC - Data Governance & Business Case]] |

Course material for each module goes in the mirrored `Resources/09 Computer Science & Data Engineering/<module>/` (and `Resources/06 Machine Learning & AI/Machine Learning/` for the ML review).

## Concept map

### Data Structures and Algorithms

**Complexity**
- [[Big-O Notation]] — definition of $\mathcal{O}(g(n))$, rules, order of growth

**Data structures**
- [[Virtual Memory Model]] — code / data / stack / heap layout; the cost model behind the structures below
- [[List]] → [[Dynamic Array]] → [[Linked List]] — append/remove/get/search costs compared
- [[Stack]] (LIFO) and [[Queue]] (FIFO) — behind depth-first and breadth-first search
- [[Binary Heap]] — priority queue; heapsort; $O(n)$ construction
- [[Binary Search Tree]] — ordered data in $O(\log n)$ if balanced
- [[Dictionary]] — hash function + index table + entries table, open addressing (linear probing)

**Hashing**
- [[Hashing Tables]] — separate chaining; why any fixed hash function has a bad input set
- [[Universal Hashing]] — random choice from $h_{a,b}(x) = ((ax+b) \bmod p) \bmod m$

**Searching**
- [[Binary Search]] — $O(\log n)$ on a sorted list
- [[Graph Codifying]] — adjacency matrix vs adjacency list
- [[Breadth First Search]] — distances and predecessors from a source vertex
- [[Depth First Search]] — goes as deep as possible, then backtracks
- [[Dijkstra's Algorithm]] — shortest paths with non-negative weights

**Sorting**
- [[Ordering Algorithms]] — comparison table; $\Omega(n\log n)$ lower bound for comparison sorts
- [[Selection Sort]], [[Bubble Sort]], [[Insertion Sort]] — $O(n^2)$ family
- [[Merge Sort]] — divide and conquer, $O(n \log n)$
- [[Quick Sort]] — pivot partitioning, $O(n \log n)$ expected, $O(n^2)$ worst

### Models and TDA
Indexed in [[MOC - Models and Topological Data Analysis]]: sequence models ([[Recurrent Neural Networks]], [[Long Short-Term Memory]], [[Transformer]]), time series ([[KPSS Test]], [[SARIMA Model]], [[Holt-Winters Method]]), clustering ([[DBSCAN]], [[Gaussian Mixture Model]], [[Spectral Clustering]]) and text embeddings ([[Embeddings]], [[Approximate Nearest Neighbor Search]]). TDA half: persistence ([[Persistent Homology]], [[Persistence Diagram]], [[Bottleneck Distance]]), TDA for ML ([[Persistence Diagram Vectorization]], [[Topological Features for Neural Networks]]), Mapper tuning ([[Mapper Hyperparameter Ranking]]) and projections ([[Multidimensional Scaling]], [[UMAP]], [[t-SNE]]).

### Databases & SQL
Indexed in [[MOC - Databases & SQL]]: the relational model ([[Primary Key]], [[Foreign Key]], [[Database Normalization]]), queries ([[SELECT Statement]], [[SQL Joins]], [[SQL Aggregate Functions]], [[SQL Window Functions]], [[Common Table Expression]]), database programming ([[SQL View]], [[Stored Procedure]], [[Database Transaction]]), and the project tools [[Tableau]] and [[Scrum]].

### MLOps
Indexed in [[MOC - Machine Learning Operations]]: projects and pipelines ([[Python Project Structure]], [[Machine Learning Pipelines]], [[Kedro]]), experiments ([[MLflow Tracking]], [[Optuna]]), deployment ([[Docker Containers]], [[Model Serving API]], [[Model Dashboards]], [[Data Drift and Model Monitoring]]) and generative AI ([[GenAIOps]], [[LLM Evaluation]]).

### Data Governance & Business Case
Indexed in [[MOC - Data Governance & Business Case]]: [[Data Governance]], [[Business Case]], quality ([[Data Quality]], [[Data Wrangling]]), protection ([[Data Protection Techniques]], [[Differential Privacy]]), security ([[Access Control]]) and fairness ([[Algorithmic Bias]], [[Fairness Metrics]]).

### Cloud Computing
Indexed in [[MOC - Cloud Computing]]: fundamentals ([[Cloud Computing]], [[Cloud Service Models]], [[Cloud Security]], [[Cloud Cost Management]]), data services ([[Object Storage]], [[Azure SQL Database]], [[Azure Databricks]]), deployment ([[FastAPI]], [[Azure App Service]], [[Azure ML Web Service Deployment]], [[Serverless Computing]]) and federated learning ([[Federated Learning]], [[Federated Averaging (FedAvg)]]).

## Key dependency chains

```
Big-O Notation
   ├─► List ─► Dynamic Array ─► Linked List        (cost trade-offs)
   ├─► Hashing Tables ─► Universal Hashing
   │        └─► Dictionary (open addressing variant)
   ├─► Binary Search  (needs a sorted list ◄── Sorting)
   └─► Sorting: Selection/Bubble/Insertion ─► Merge Sort / Quick Sort

Graph Codifying (adjacency list) ─► Breadth First Search (Queue)
                               ├─► Depth First Search (Stack)
                               └─► Dijkstra's Algorithm (Binary Heap)
Dictionary ─► Graph Codifying (adjacency list *is* a dictionary)
```

## Exam focus

Data Structures and Algorithms was assessed with three activities:
- Sort a list with at least three algorithms, and say which are stable, with an example.
- Place keys with a universal hash function, invert $y=(ax+b)\bmod p$, and build the index and entries tables of a dictionary.
- Trace depth-first search, breadth-first search and Dijkstra on small weighted graphs.

_Fill in the other modules once their format is known._

## Open questions

- [ ] Official course name and code for this class — rename this MOC and set `course_code`.
- [ ] Module schedule: which modules are done, current, upcoming, and how each is assessed? Drives the population order.
- [x] Does the TDA Review module cover anything beyond MA2007B (e.g. persistence landscapes, vectorisations for ML)? Yes: filtrations, persistence, diagram distances, vectorization, TDA with neural networks, Mapper hyperparameter ranking and dimension reduction. Notes added 2026-12-18 with `course_code: MA3001B`.
- [x] Correctness flags in the DSA notes ([[Universal Hashing]], [[Big-O Notation]], [[Binary Search]], [[Dynamic Array]], unfinished sorts): fixed by 2026-12-23, with CORRECTED markers in the notes.
