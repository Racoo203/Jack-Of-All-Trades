---
title: "Revised Simplex Method"
domain: "Optimization & Control"
course: "Linear Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Tema 3. El método gráfico y el método simplex"
unit: "Simplex Method"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Sesión 14 (Método simplex matricial); Tema 6 Dualidad slides (tabla primal-dual, forma matricial)"
tags: [deterministic-optimization, linear-programming, simplex]
---
## Definition
The **revised (matrix) simplex method** performs the [[Simplex Method]] using the basis matrix $B$ (the columns of $A$ of the current basic variables) instead of updating the whole tableau. For $\max c^Tx$ s.t. $Ax=b$, $x\ge0$, with partition $A=[B\ N]$ and $c=(c_B,c_N)$, each iteration computes:
1. $x_B=B^{-1}b$, the current basic solution.
2. The **simplex multipliers** $y^T=c_B^TB^{-1}$ (the dual solution).
3. The **reduced costs** $\bar c_j=y^Ta_j-c_j$ for nonbasic $j$. If all are $\ge0$, stop: the solution is optimal. Otherwise choose $k$ with $\bar c_k<0$.
4. The entering column $d=B^{-1}a_k$. If $d\le0$, the LP is unbounded.
5. The ratio test $\min\{(x_B)_i/d_i:d_i>0\}$, then replace the leaving column of $B$ by $a_k$.

## Properties
### The whole tableau in matrix form
Every entry of the current tableau is a function of $B^{-1}$:

| | $x_B$ | $x_N$ | RHS |
|---|---|---|---|
| row 0 | $0$ | $c_B^TB^{-1}N-c_N^T$ | $c_B^TB^{-1}b$ |
| rows $1..m$ | $I$ | $B^{-1}N$ | $B^{-1}b$ |

When the initial basis is the slack basis, $B^{-1}$ can be read directly from the slack columns of any later tableau, and $y^T=c_B^TB^{-1}$ from their row-0 entries. This is the "tabla primal-dual" of the course: the optimal tableau contains both the primal and the dual solution.

<!-- ADDED: canonical, not in course sources -->
### Why it is used
It needs only $B^{-1}$ (in practice an LU factorization of $B$, updated after each pivot) and the columns actually examined. Large sparse problems with $n\gg m$ therefore cost far less than updating a dense tableau. The same formulas drive post-optimal analysis: changing $b$ changes $x_B=B^{-1}b$; changing $c$ changes $\bar c_N$; adding a column $a_{new}$ needs only $\bar c_{new}=y^Ta_{new}-c_{new}$. See [[Sensitivity Analysis (LP)]].

<!-- ADDED: canonical, not in course sources -->
## Examples
For $\max 3x_1+5x_2$ with $x_1\le4$, $2x_2\le12$, $3x_1+2x_2\le18$ (worked by tableau in [[Simplex Method]]), the optimal basis is $(s_1,x_2,x_1)$:
$$B=\begin{pmatrix}1&0&1\\0&2&0\\0&2&3\end{pmatrix},\qquad B^{-1}=\begin{pmatrix}1&\tfrac13&-\tfrac13\\0&\tfrac12&0\\0&-\tfrac13&\tfrac13\end{pmatrix}.$$
- $x_B=B^{-1}(4,12,18)^T=(2,6,2)$, so $s_1=2$, $x_2=6$, $x_1=2$.
- $y^T=c_B^TB^{-1}=(0,5,3)B^{-1}=(0,\tfrac32,1)$.
- The objective is $y^Tb=18+18=36$, equal to $c^Tx$.
- The slack reduced costs are $y\ge0$, confirming optimality.

## See also
[[Simplex Method]], [[LP Duality]], [[Sensitivity Analysis (LP)]], [[Dual Simplex Method]], [[Invertible Matrix Theorem]]
