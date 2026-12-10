---
subject: Linear Algebra
type: MOC
course_code: MA1036
course_name_es: "Fundamentación del álgebra lineal"
domain: Mathematical Foundations
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - linear-algebra
---
## Where the notes live

The vault is filed by concept, not by course. Every note from this course carries `course_code: MA1036` in its frontmatter (plus `course_name`, and `course_unit` where the course had chapters), so this page is the course index. Concept folders holding its notes:

- `01 Mathematical Foundations/Linear Algebra/` (18)

```base
views:
  - type: table
    name: "MA1036 notes"
    filters:
      and:
        - 'note.course_code == "MA1036"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.unit
      - note.status
      - note.course_unit
```

## Concept narrative

MA1036 (Tecnológico de Monterrey, 5-week block, 2023) takes the matrix algebra of its prerequisite (MA1030) and recasts it geometrically: vectors live in a [[Vector Space]], and the course asks which sets of vectors describe a space efficiently, how to measure lengths and angles in it, and how linear maps act on it. Its four modules build exactly the toolkit that later courses in this vault use without re-deriving: PCA (Multivariate), quadratic-form tests (Non-linear Optimization), spectral decompositions of transition matrices (Stochastic Optimization), state-space models (control).

**Module I — vector spaces.** A [[Linear Combination and Span|linear combination]] builds new vectors from old; the [[Linear Combination and Span|span]] of a set is everything you can reach. A set is [[Linear Independence|linearly independent]] when no vector is redundant. An independent spanning set is a [[Basis and Dimension|basis]], and every basis of a space has the same size, its dimension. Spans are always [[Subspace|subspaces]], which is why the whole theory stays closed under these operations.

**Module II — inner products and orthogonality.** An [[Inner Product Space|inner product]] adds geometry: norm, angle, distance, Cauchy–Schwarz. Orthogonal vectors are automatically independent, so an [[Orthonormal Basis]] makes coordinates trivial ($c_i=\langle v,u_i\rangle$). The [[Orthogonal Projection]] onto a subspace is the closest point in it, which is the geometric content of least squares (the course's data-fitting activity). The [[Gram-Schmidt Process]] turns any basis into an orthonormal one; applied to $1,x,x^2,\dots$ under $\int_{-1}^{1}fg\,dx$ it produces the Legendre [[Orthogonal Polynomials]] (the optional challenge project, with Hermite and Laguerre variants).

**Module III — linear transformations.** A [[Linear Transformation]] between finite-dimensional spaces is a matrix once bases are fixed. Its [[Kernel and Image]] measure what it kills and what it reaches, and the [[Rank-Nullity Theorem]] (the course's "Teorema de la Dimensión") ties them together. The [[Determinant]] is the factor by which a map scales area/volume (the self-study handout), and invertibility has many equivalent faces collected in the [[Invertible Matrix Theorem]].

**Module IV — eigenvalues and eigenvectors.** [[Eigenvalues and Eigenvectors|Eigenvectors]] are the directions a map only stretches. When there are enough of them, [[Diagonalization]] $A=PDP^{-1}$ decouples the map, which the course applies to systems of linear ODEs (predator–prey). For symmetric matrices the [[Spectral Theorem]] guarantees an orthonormal eigenbasis, which is what makes [[Principal Component Analysis]] work: the course's problem situation ranks employees by projecting centred data onto the leading eigenvector of the covariance matrix.

## Concept map

### Vector Spaces (Módulo I: Espacios vectoriales)
- [[Vector Space]] — set with $+$ and scalar multiplication satisfying 10 axioms; $\mathbb{R}^n$, $P_n$, $M_{m\times n}$, $C[a,b]$
- [[Subspace]] — nonempty, closed under $+$ and scalar multiples; contains $\mathbf 0$
- [[Linear Combination and Span]] — $\operatorname{span}(S)=\{\sum c_iv_i\}$, the smallest subspace containing $S$
- [[Linear Independence]] — $\sum c_iv_i=\mathbf 0\Rightarrow$ all $c_i=0$; test via rank / pivots
- [[Basis and Dimension]] — independent spanning set; all bases have $\dim V$ elements; coordinates are unique
- [[Normed Vector Space]] — norms, $\ell^2$, $L^2$; infinite-dimensional function spaces (added from F1009, homework 4)

### Inner Product and Orthogonality (Módulo II: Producto interior)
- [[Inner Product Space]] — $\langle\cdot,\cdot\rangle$ symmetric, linear, positive definite; $\lVert v\rVert=\sqrt{\langle v,v\rangle}$; Cauchy–Schwarz
- [[Orthonormal Basis]] — $\langle u_i,u_j\rangle=\delta_{ij}$; $v=\sum\langle v,u_i\rangle u_i$; orthogonal matrices $Q^TQ=I$
- [[Orthogonal Projection]] — $\operatorname{proj}_W v=\sum\langle v,u_i\rangle u_i$; best approximation; least squares $A^TA\hat x=A^Tb$
- [[Gram-Schmidt Process]] — $w_k=v_k-\sum_{j<k}\operatorname{proj}_{w_j}v_k$; QR factorization
- [[Orthogonal Polynomials]] — Legendre (Rodrigues' formula, three-term recurrence), Hermite, Laguerre

### Linear Transformations (Módulo III: Transformaciones lineales)
- [[Linear Transformation]] — $T(au+bv)=aT(u)+bT(v)$; standard matrix $[T]=[T(e_1)\cdots T(e_n)]$
- [[Kernel and Image]] — $\ker T$ and $\operatorname{im}T$ are subspaces; $T$ injective iff $\ker T=\{0\}$
- [[Rank-Nullity Theorem]] — $\dim\ker T+\dim\operatorname{im}T=\dim V$
- [[Determinant]] — $\operatorname{area}(T(R))=\lvert\det[T]\rvert\operatorname{area}(R)$; multiplicative
- [[Invertible Matrix Theorem]] — invertible $\iff\det\neq0\iff$ full rank $\iff\ker=\{0\}\iff 0$ not an eigenvalue

### Eigen Theory (Módulo IV: Valores y vectores propios)
- [[Eigenvalues and Eigenvectors]] — $Av=\lambda v$, $v\neq0$; roots of $\det(A-\lambda I)=0$
- [[Diagonalization]] — $A=PDP^{-1}$ iff $n$ independent eigenvectors; $A^k=PD^kP^{-1}$; solves $x'=Ax$
- [[Spectral Theorem]] — real symmetric $\Rightarrow A=Q\Lambda Q^T$, real eigenvalues, orthonormal eigenvectors

### Applications covered in this course, with notes elsewhere
- [[Principal Component Analysis]] — problem situation "Ranking de Empleados" (centred data, covariance matrix, leading eigenvector)
- [[Simple Linear Regression and Least Squares]] — data-fitting activity (linear and log-linearised exponential fits)
- [[Matrix Algebra Foundations for Multivariate Analysis]] — transpose/inverse/quadratic-form reference used by 06
- [[Definiteness of Quadratic Forms]] — eigenvalue test for definiteness, used in optimization

## Key dependency chains

```
Linear Combination & Span ──► Linear Independence ──► Basis & Dimension
        │                                                   │
        ▼                                                   ▼
     Subspace ◄──────────────── Kernel & Image ◄──── Linear Transformation
                                     │                      │
                                     ▼                      ▼
                             Rank-Nullity Theorem       Determinant
                                     └──────► Invertible Matrix Theorem ◄──┘
                                                         │
Inner Product ──► Orthonormal Basis ──► Orthogonal Projection ──► Least squares / regression
                        ▲                     │
                        └── Gram-Schmidt ◄────┘──► Orthogonal Polynomials (Legendre)

Eigenvalues & Eigenvectors ──► Diagonalization ──► systems x' = Ax, A^k
            │
            └──► Spectral Theorem (symmetric) ──► PCA, definiteness of quadratic forms
```

## Exam focus

The course's argumentative exam (50%) and WebAssign homework centred on:
- Deciding independence / spanning / basis for a concrete set and computing dimension.
- Gram-Schmidt on three vectors in $\mathbb{R}^3$, then coordinates of a vector in the orthonormal basis (see the worked example in [[Gram-Schmidt Process]]).
- Least-squares line through data, including log-linearising an exponential model.
- Standard matrix, kernel and image of a given map; verifying rank–nullity.
- Eigenvalues/eigenvectors by hand for $2\times2$ / $3\times3$; diagonalizing; solving $x'=Ax$.
- PCA by hand on a small covariance matrix: share of variance $\lambda_1/\sum\lambda_i$.

## Glossary (ES → EN)

| Español (en clase) | Note |
|---|---|
| Espacio vectorial | [[Vector Space]] |
| Subespacio | [[Subspace]] |
| Combinación lineal, espacio generado | [[Linear Combination and Span]] |
| Dependencia / independencia lineal | [[Linear Independence]] |
| Base, dimensión | [[Basis and Dimension]] |
| Producto interior, norma | [[Inner Product Space]] |
| Base ortonormal | [[Orthonormal Basis]] |
| Proyección ortogonal | [[Orthogonal Projection]] |
| Proceso de Gram-Schmidt | [[Gram-Schmidt Process]] |
| Polinomios ortogonales (Legendre, Hermite, Laguerre) | [[Orthogonal Polynomials]] |
| Transformación lineal | [[Linear Transformation]] |
| Núcleo e imagen | [[Kernel and Image]] |
| Teorema de la dimensión | [[Rank-Nullity Theorem]] |
| Valores y vectores propios | [[Eigenvalues and Eigenvectors]] |
| Diagonalización | [[Diagonalization]] |
| Análisis de componentes principales (ACP) | [[Principal Component Analysis]] |

## Open questions

- [ ] Sources: the Canvas download has no lecture slides or class notes, only the syllabus, activities and the problem-situation brief. Theory in every note is canonical (textbook: Poole, *Linear Algebra*, 3e, per the syllabus); worked examples come from the activities. Check notation against your own class notes if you have them.
- [ ] Not ingested: the WebAssign homework/quizzes (not downloadable), the SharePoint links in `_Links`, the Hermite and Laguerre challenge PDFs beyond their definitions, the population-modelling spreadsheet.
- [ ] The Module II folder also holds an intro-to-ODEs activity (`S1_A1_Introducción a las Ecuaciones Diferenciales Ordinarias.pdf`); left for the Differential Equations batch.
- [ ] [[Hessian Matrix]] is linked from Non-linear Optimization but belongs to multivariable calculus; deferred to Calculus & Analysis.
- [ ] Prerequisite MA1030 (matrix algebra: row reduction, matrix inverse) has no sources in Resources; row reduction is used but not given its own note yet.
