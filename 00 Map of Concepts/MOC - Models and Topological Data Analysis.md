---
subject: Models and Topological Data Analysis
type: MOC
course_code: MA3001B
course_name_es: "Modelos y Análisis Topológico de Datos"
domain: multiple
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - final-semester
  - models-tda
---
## Where the notes live

Final-semester module of MA3001B ([[MOC - Final Semester Data Science Modules]]). Both halves are indexed here. Notes are filed by concept:

- `06 Machine Learning & AI/Deep Learning/` (sequence models, InfoNCE)
- `06 Machine Learning & AI/Machine Learning/Clustering/` (clustering)
- `03 Stochastic Processes/Time Series Analysis/` (time series)
- `02 Probability & Statistics/Statistical Inference/` (AIC/BIC, EM)
- `09 Computer Science & Data Engineering/Data Structures and Algorithms/` (embeddings and vector search)
- `01 Mathematical Foundations/Topological Data Analysis/` (filtrations, persistence, vectorization, Mapper ranking)
- `02 Probability & Statistics/Multivariate Statistics/Dimension Reduction/` (MDS/PCoA, t-SNE, UMAP, NMF)
- `01 Mathematical Foundations/Linear Algebra/Eigen Theory/` (SVD)

New notes from this module carry `course_code: MA3001B` and the tag `models-tda`. Four existing time-series notes and six MA2007B topology notes were extended rather than duplicated; they keep their original course code and are listed under their week or session below.

```base
views:
  - type: table
    name: "Models and TDA notes"
    filters:
      and:
        - 'note.course_code == "MA3001B"'
        - 'file.hasTag("models-tda")'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.course_unit
      - note.status
```

## Concept narrative

The module ran on two tracks. Professor A covered unsupervised learning (clustering) and TDA. Professor B's block (weeks 4-8) went from "a model that learns on its own" to "a model with statistical structure", then compared both on the same series of the Reto.

Week 4 starts with networks: a simple RNN stalls on long windows because of vanishing gradients; gated cells (LSTM, GRU) and self-attention (Transformer) fix the memory problem, yet a naive forecast is still hard to beat. Weeks 5-7 supply the statistics the networks lacked. They diagnose stationarity with ADF and KPSS, decompose with STL, and choose lags and periods with the ACF, PACF, CCF and periodogram. Then they clean outliers with a robust residual rule and fit SARIMA models through the Box-Jenkins cycle, selected with AIC/BIC and checked with Ljung-Box. Week 8 adds Holt-Winters and closes with a rolling-origin benchmark scored with MASE. A separate workshop on text embeddings applies the Transformer encoder to text, together with contrastive training, vector search and retrieval metrics.

The TDA track (six sessions) reviews simplicial complexes and Betti numbers from MA2007B, then goes where that course stopped. A filtration grows a complex with a scale parameter, and persistent homology records when each component, loop or cavity is born and dies. Diagrams and barcodes display those lifetimes, and bottleneck or Wasserstein distances compare them, backed by the stability theorem. Session 4 returns to Mapper and to the projections used as lenses (PCA, PCoA, t-SNE, UMAP). Session 5 asks how to choose Mapper's hyperparameters when there is no single correct graph: a grid scored for coverage, parsimony, homogeneity and stability, ranked with declared weights, Borda or Pareto, with $\eta^2$ for which hyperparameter matters. Session 6 turns diagrams into fixed-length vectors and feeds them to neural networks.

## Concept map

### Algoritmos de agrupamiento (Professor A)
- [[Hierarchical Cluster Analysis]] (existing, MA2003B): trees and dendrograms
- [[DBSCAN]]: core points with $\lvert N_\varepsilon(x)\rvert\ge m$, clusters as density-connected sets, noise label
- [[Mean Shift Clustering]]: $x\leftarrow m(x)$, gradient ascent on a kernel density, number of clusters set by the bandwidth
- [[Gaussian Mixture Model]]: $p(x)=\sum_k\pi_k\mathcal N(x\mid\mu_k,\Sigma_k)$, soft assignments
- [[Expectation-Maximization Algorithm]]: E-step responsibilities, M-step weighted MLEs, likelihood never decreases
- [[Spectral Clustering]]: bottom eigenvectors of $L=D-W$, then k-means

### Semana 4: Redes secuenciales y Transformers
- [[Recurrent Neural Networks]]: $h_t=\tanh(W_xx_t+W_hh_{t-1}+b)$; many-to-one and many-to-many
- [[Vanishing Gradient Problem]]: gradient scaled by up to $\lVert W_h\rVert^{T-k}$; clipping for explosion
- [[Long Short-Term Memory]]: $c_t=f_t\odot c_{t-1}+i_t\odot\tilde c_t$; 4x parameters
- [[Gated Recurrent Units]]: $h_t=(1-z_t)\odot h_{t-1}+z_t\odot\tilde h_t$; 3x parameters
- [[Self-Attention]]: $\operatorname{softmax}(QK^\top/\sqrt{d_k})V$, multi-head, causal mask
- [[Transformer]]: attention + feed-forward + residual + LayerNorm, sinusoidal positional encoding

### Semana 5: Procesos estocásticos, estacionariedad y descomposición
- [[Stochastic Process]], [[Weak Stationarity]], [[Random Walk]] (existing): process versus realisation, unit root
- [[Dickey-Fuller Test]] (extended): ADF regression, $H_0$ unit root
- [[KPSS Test]]: $H_0$ stationary; four-case reading table with ADF
- [[Time Series - Trend and Seasonal Decomposition]] (extended): additive versus multiplicative, log link, STL

### Semana 6: Estacionalidad, ACF/PACF, correlación cruzada y análisis espectral
- [[Autocorrelation Function]] (extended): $\pm1.96/\sqrt n$ bands, pattern table, PACF
- [[Cross-Correlation Function]]: $\rho_{xy}(k)=\operatorname{Cov}(x_{t+k},y_t)/\sigma_x\sigma_y$; lead/lag, prewhitening, spurious correlation
- [[Periodogram]]: $I(f_j)=\frac1N\lvert\sum_t y_te^{-2\pi if_jt}\rvert^2$; period $=1/f$; Welch, leakage

### Semana 7: Atípicos, AR, ARIMA/SARIMA y AIC/BIC
- [[Time Series Outlier Detection]]: additive, level shift, innovational; modified z-score on the robust STL remainder, $\lvert z\rvert>3.5$
- [[Autoregressive Process]] (existing): AR($p$)
- [[ARIMA Model]]: $\phi(B)(1-B)^dy_t=c+\theta(B)\varepsilon_t$; Box-Jenkins cycle
- [[SARIMA Model]]: seasonal polynomials in $B^s$; airline model
- [[Information Criteria (AIC and BIC)]]: $2k-2\ln\hat L$ versus $k\ln n-2\ln\hat L$; same $d$, $D$ only
- [[Ljung-Box Test]]: $Q=n(n+2)\sum\hat\rho_k^2/(n-k)\sim\chi^2_{h-p-q}$

### Semana 8: Suavizado exponencial y benchmark integrador
- [[Exponential Smoothing]] (existing): simple exponential smoothing
- [[Holt-Winters Method]]: level, trend and season updates; damped trend
- [[Forecast Accuracy Measures]] (extended): MAE, RMSE, MASE, naive baselines
- [[Time Series Cross-Validation]]: chronological split, rolling origin, leakage rules

### Taller: Text Embeddings
- [[Embeddings]]: $f_\theta=\operatorname{norm}\circ\operatorname{pool}\circ\operatorname{Enc}_\theta\circ\tau$; $\lVert u-v\rVert^2=2-2\cos(u,v)$ on the sphere
- [[InfoNCE Loss]]: softmax cross-entropy over one positive and $B-1$ negatives, temperature $\tau$
- [[Approximate Nearest Neighbor Search]]: HNSW, IVF, product quantization
- [[Retrieval Evaluation Metrics]]: Recall@k, Hit@k, MRR, nDCG@k

### TDA Sesión 1: Complejos simpliciales
- [[Simplicial Complex]], [[Simplex]] (existing, MA2007B)
- [[Triangulation and Euler Characteristic]] (extended): cylinder, Möbius band, torus, Klein bottle, $\mathbb{RP}^2$ and sphere from a glued square; why a $2\times2$ grid is not enough

### TDA Sesión 2: Cadenas, operador frontera y números de Betti
- [[Chain Group]], [[Boundary Operator]], [[Homology Group]] (existing, MA2007B)
- [[Betti Numbers]] (extended): hollow tetrahedron by ranks; $\mathbb Z_2$ table for nine spaces; $\mathbb Z_2$ versus rational coefficients

### TDA Sesión 3: Diagramas de persistencia
- [[Simplicial Filtration]]: monotone $f$, $K_t=\{\sigma: f(\sigma)\le t\}$; Čech, Rips, alpha, lower-star, cubical; radius versus diameter; choosing the filtration and its scale
- [[Čech Complex]] (extended, corrected): open versus closed balls; smallest enclosing ball; square of side 3
- [[Persistent Homology]]: $H_k^{i,j}=\operatorname{Im}(H_k(K_i)\to H_k(K_j))$; elder rule; reduction algorithm; square of side 3 gives $H_1=\{(1.5,2.121)\}$
- [[Persistence Diagram]]: points $(b,d)$ plus the diagonal; barcode; `ripser`, `persim`, `tadasets`
- [[Bottleneck Distance]]: $d_B=\inf_\eta\sup\lVert x-\eta(x)\rVert_\infty$, Wasserstein $W_p$; stability $d_B\le\lVert f-g\rVert_\infty$
- [[Persistent Set]] (corrected example)

### TDA Sesión 4: Algoritmo Mapper y reducción de dimensionalidad
- [[Mapper Algorithm]] (extended): when to use it; lens, cover $w=R/(1+(n-1)(1-p))$, preimages, clustering, nerve up to dimension 1
- [[Multidimensional Scaling]]: PCoA $B=-\tfrac12JD^{(2)}J$; equals PCA on Euclidean distances; non-metric MDS and stress
- [[t-SNE]]: perplexity, Student-$t$ kernel, $\mathrm{KL}(P\Vert Q)$; local structure only
- [[UMAP]]: kNN graph, fuzzy union, cross-entropy; `n_neighbors`, `min_dist`; has `transform`
- [[Non-negative Matrix Factorization]]: $V\approx WH$, $W,H\ge0$; multiplicative updates
- [[Singular Value Decomposition]]: $A=U\Sigma V^\top$; Eckart-Young; truncated SVD (LSA)
- [[Distance and Similarity Measures in Data Science]] (extended): Bray-Curtis, not a metric

### TDA Sesión 5: Ranking de hiperparámetros en Mapper
- [[Mapper Hyperparameter Ranking]]: coverage, parsimony $V/N$, homogeneity, stability over 80% subsamples, $\beta_1=E-V+C$; composite score, Borda, Pareto; $\eta^2$ and permutation importance; seed uncertainty

### TDA Sesión 6: Features topológicas para redes neuronales
- [[Persistence Diagram Vectorization]]: statistics and persistent entropy, Betti curves, persistence images, landscapes; their hyperparameters
- [[Topological Features for Neural Networks]]: features as input, PersLay $f(D)=\rho(\sum w\,\phi)$, topological losses, neural persistence; course experiment
- [[Clustering Evaluation Metrics]]: ARI, NMI, purity, silhouette

## Key dependency chains

```
Neural Networks ─► Recurrent Neural Networks ─► Vanishing Gradient Problem
                         ├─► Long Short-Term Memory / Gated Recurrent Units
                         └─► Self-Attention ─► Transformer ─► Embeddings ─► InfoNCE Loss
                                                                   └─► Approximate NN Search ─► Retrieval Evaluation Metrics

Stochastic Process ─► Weak Stationarity ─► Dickey-Fuller (ADF) + KPSS ─► differencing (d, D)
Decomposition (classical, STL) ─► Time Series Outlier Detection
ACF / PACF / CCF / Periodogram ─► choose p, q, P, Q, s (and the network window L)
        └─► ARIMA ─► SARIMA ─► AIC/BIC ranking ─► Ljung-Box diagnosis ─► forecast + interval
Exponential Smoothing ─► Holt ─► Holt-Winters (damped)
All forecasters ─► Forecast Accuracy Measures (MASE) under Time Series Cross-Validation (rolling origin)

K-means ─► Gaussian Mixture Model (soft, via EM) ; Spectral Clustering (k-means on eigenvectors)
Kernel density ─► Mean Shift ; density reachability ─► DBSCAN

Simplicial Complex ─► Boundary Operator ─► Betti Numbers
Point cloud + metric ─► Simplicial Filtration (Čech / Rips / alpha) ─► Persistent Homology
        ─► Persistence Diagram ─┬─► Bottleneck / Wasserstein (stability)
                                └─► Vectorization ─► Topological Features for Neural Networks
Lens (PCA / MDS / t-SNE / UMAP) + cover + clusterer ─► Mapper graph ─► Mapper Hyperparameter Ranking
```

## Exam focus

The module was assessed through weekly logbooks on the Reto series rather than a written exam. Topics the deliverables emphasise:
- A naive baseline and a chronological, leakage-free split in every comparison.
- ADF and KPSS before and after transforming; justifying additive versus multiplicative decomposition.
- Reading ACF/PACF patterns and periodogram peaks; frequency versus period; the sign convention of `ccf`.
- The outlier rule and what to do with a flagged point.
- An AIC/BIC table with residual diagnostics; why AIC cannot compare models with different $d$ or $D$.
- MAE, RMSE and MASE averaged over at least 5 forecast origins, with a reasoned model recommendation.
- Parameter counts of RNN, GRU and LSTM; why attention needs positional encoding; attention weights versus the PACF.
- TDA assignments (Sesiones 1-5): triangulations entered in `simplicial`; Betti numbers of the nine standard spaces; diagrams and barcodes of four `tadasets` clouds compared by distances; Mapper with KeplerMapper or giotto-tda; the Mapper hyperparameter ranking activity.
- Reading a diagram: birth, death, persistence; radius versus diameter convention; which features are noise.

## Glossary (ES → EN)

| Español | English note |
|---|---|
| desvanecimiento del gradiente | [[Vanishing Gradient Problem]] |
| auto-atención | [[Self-Attention]] |
| compuerta de olvido / entrada / salida | forget / input / output gate ([[Long Short-Term Memory]]) |
| compuerta de actualización / reinicio | update / reset gate ([[Gated Recurrent Units]]) |
| raíz unitaria | unit root ([[Dickey-Fuller Test]]) |
| descomposición aditiva / multiplicativa | [[Time Series - Trend and Seasonal Decomposition]] |
| correlación cruzada | [[Cross-Correlation Function]] |
| periodograma, fuga espectral | [[Periodogram]], spectral leakage |
| atípicos (aditivos, cambio de nivel, innovacionales) | [[Time Series Outlier Detection]] |
| criterios de información | [[Information Criteria (AIC and BIC)]] |
| suavizado exponencial, tendencia amortiguada | [[Holt-Winters Method]], damped trend |
| validación de origen móvil | rolling origin ([[Time Series Cross-Validation]]) |
| baseline ingenuo (estacional) | (seasonal) naive forecast ([[Forecast Accuracy Measures]]) |
| algoritmos de agrupamiento | clustering ([[DBSCAN]], [[Mean Shift Clustering]], [[Gaussian Mixture Model]], [[Spectral Clustering]]) |
| búsqueda semántica, índice vectorial | [[Approximate Nearest Neighbor Search]] |
| triangulación, simplejo, complejo simplicial | [[Triangulation and Euler Characteristic]], [[Simplex]], [[Simplicial Complex]] |
| operador frontera, ciclos y bordes | [[Boundary Operator]] |
| filtración | [[Simplicial Filtration]] |
| homología persistente, nacimiento y muerte | [[Persistent Homology]] |
| diagrama de persistencia, código de barras | [[Persistence Diagram]] |
| paisajes, imagen de persistencia, curva de Betti | [[Persistence Diagram Vectorization]] |
| lente, cubrimiento, traslape, nervio | lens, cover, overlap, nerve ([[Mapper Algorithm]]) |
| cobertura, parsimonia, homogeneidad, estabilidad | [[Mapper Hyperparameter Ranking]] |
| escalamiento multidimensional, análisis de coordenadas principales | [[Multidimensional Scaling]] |
| factorización de matrices no negativas | [[Non-negative Matrix Factorization]] |
| índice de Rand ajustado, silueta | [[Clustering Evaluation Metrics]] |

## Open questions

- [ ] The 8-week syllabus page also lists VAR models, the Granger causality test and hybrid ARIMA-LSTM models (Professor A's track, weeks 7-8, marked "projected"). Professor B's course repo replaced those weeks, so no notes were written. Were they taught?
- [ ] Clustering notes are canonical: the Professor A sources (slides or notebooks) were not in the download. Check notation against your own notes if you have them.
- [ ] Sources used: the Canvas pages, notebook N1, and the course repo Models_MA3001B (propuesta, week 4-8 slides and notebooks summarised in the propuesta, text-embeddings slides). Not ingested: `Tutorial_Annotated_Transformer.ipynb`, and the two Canvas datasets beyond the airline example.
- [x] TDA half done 2026-12-18 from `Resources/01 Mathematical Foundations/Geometry and Topology for Data Science/MA3001B TDA Review/`: six decks, the scanned notes of Sesiones 2-3 (OCR), DimensionReduction, Sesión 6 and both Sesión 5 notebooks, and the assignment pages. Not ingested: the GeoGebra and widget links of Sesión 3, `aux_functions.py` beyond `pcoa`, and the two loose images.
- [ ] Sessions 1-2 slides are mostly images, so the triangulation pictures were not transcribed. The vault's triangulations are standard ones checked in code. Compare them with your own drawings.
- [x] Fixed 2026-12-20. [[Vietoris-Rips Complex]] (MA2007B): its example says Rips and Čech coincide at $r=0.5$ on the unit square. With the Čech note's open balls they do not: Rips ($d\le2r$) has the four sides at $r=0.5$, and Čech has none. The example also listed the diagonal pair confusingly. Corrected, along with the [[Homology Group]] annulus wording and the cosine-distance sentence in [[Distance and Similarity Measures in Data Science]].
