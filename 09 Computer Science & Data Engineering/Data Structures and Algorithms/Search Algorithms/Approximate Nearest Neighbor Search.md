---
title: "Approximate Nearest Neighbor Search"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Taller Text Embeddings"
unit: "Search Algorithms"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): text-embeddings slides; Malkov and Yashunin, HNSW (2018); Jegou, Douze and Schmid, product quantization (2011)"
tags: [data-structures-algorithms, models-tda, vector-search]
---

## Definition
**$k$-nearest-neighbour search**: given $N$ vectors in $\mathbb R^d$ and a query $q$, return the $k$ vectors closest to $q$ (by distance or by [[Dot Product|inner product]]). Exact search by brute force costs $O(Nd)$ per query, which is too slow for real-time search over $10^7$ or more [[Embeddings|embeddings]]. **Approximate nearest neighbour** (ANN) search returns most of the true neighbours much faster, trading a little recall for speed and memory. Quality is measured as recall@$k$ against the exact answer.

## Properties
### HNSW (hierarchical navigable small world graphs)
Vectors are nodes of a multi-layer proximity graph. Upper layers contain few nodes with long-range edges; the bottom layer contains all nodes with short-range edges. A query greedily walks toward $q$ on the top layer, then descends and repeats with a wider candidate list (`ef_search`). Search cost grows roughly like $O(\log N)$, recall is high (often above 98%), and the price is memory for the edges (commonly 20-50% on top of the raw vectors) and slow inserts.

### IVF (inverted file)
[[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)|k-means]] partitions the space into $C$ Voronoi cells; each vector is stored in the list of its nearest centroid. A query compares itself with the centroids and scans only the `nprobe` closest lists, so the cost is about $C+\frac{\text{nprobe}}{C}N$ distance computations instead of $N$. Larger `nprobe` raises recall and cost. Neighbours just across a cell boundary can be missed.

### Product quantization (PQ)
Each vector is split into $M$ sub-vectors, and each sub-vector is replaced by the index of its nearest centroid in a codebook of 256 entries (one byte). A $d$-dimensional float32 vector ($4d$ bytes) becomes $M$ bytes. Distances to a query are computed from $M$ precomputed lookup tables. PQ is usually combined with IVF (IVF-PQ) for very large collections.

### Scalar and binary quantization
Storing coordinates as int8 cuts memory by 4x, and binary codes (one bit per coordinate, compared by Hamming distance) by 32x, with growing recall loss. A common pattern retrieves candidates with compressed vectors and re-ranks them with the full-precision ones.

### Choosing a metric
On normalised embeddings, cosine, inner product and Euclidean distance give the same ranking (see [[Embeddings]]), so indexes usually use inner product. Tree indexes (KD-trees) prune with the triangle inequality and degrade toward brute force in high dimension, which is why graph and quantization methods dominate.

## Examples
Memory for $10^7$ vectors with $d=1536$: float32 needs $4\times1536\times10^7\approx 61$ GB. Int8 needs about 15 GB. PQ with $M=96$ one-byte codes needs about $1$ GB plus codebooks. Libraries: FAISS, ScaNN, USearch; databases: pgvector in PostgreSQL, Qdrant, Milvus, Weaviate.

## See also
[[Embeddings]], [[Retrieval Evaluation Metrics]], [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]], [[Binary Search]], [[Hashing Tables]]
