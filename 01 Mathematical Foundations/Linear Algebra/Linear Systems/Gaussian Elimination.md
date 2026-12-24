---
title: "Gaussian Elimination"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 3, Metodos directos"
unit: "Linear Systems"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B deck M3-02 (Sistemas de ecuaciones lineales); Chapra & Canale, Numerical Methods for Engineers"
tags: [computational-mathematics, linear-algebra, linear-systems, numerical-methods]
---
## Definition
**Gaussian elimination** solves $Ax=b$ by turning $[A\mid b]$ into an upper triangular system with **row operations**:
1. exchange two rows;
2. multiply a row by $c\neq0$;
3. add to a row a multiple of another.

**Forward elimination.** For $k=1,\dots,n-1$ and each row $i>k$:
$$
m_{ik}=\frac{a_{ik}}{a_{kk}},\qquad R_i\leftarrow R_i-m_{ik}R_k .
$$
$a_{kk}$ is the **pivot**.

**Back substitution.** From the last to the first,
$$
x_i=\frac1{a_{ii}}\Big(b_i-\sum_{j>i}a_{ij}x_j\Big).
$$

**Gauss-Jordan** also makes zeros above each pivot and makes the pivots 1, until $[I\mid x]$ remains.

## Properties
### Row operations do not change the solutions
Each one can be undone by another of the same type, so every solution of the old system solves the new one and vice versa. $\blacksquare$

### Pivoting
If $a_{kk}=0$ it is necessary to exchange rows. **Partial pivoting** always does it: it brings to position $k$ the row $i\geq k$ with the largest $\lvert a_{ik}\rvert$. Then every $\lvert m_{ik}\rvert\le1$ and the rounding errors are not multiplied.

*Why it matters.* Take $\varepsilon=10^{-20}$ and
$$
\varepsilon x+y=1,\qquad x+y=2,
$$
whose solution is almost $(1,1)$. Without exchanging, $R_2$ becomes $(1-10^{20})y=2-10^{20}$. In double precision both sides are rounded to $-10^{20}$, so $y=1$ and $x=(1-1)/\varepsilon=0$. Exchanging the rows gives $(1,1)$. The system was not at fault; the algorithm was.

### If no pivot is found
All the entries of the column from $k$ down are zero, so $A$ is singular. A final row $[0\cdots0\mid c]$ with $c\ne0$ means there is no solution, and with $c=0$, there are infinitely many if the system is consistent ([[System of Linear Equations]]).

### Cost
Eliminating column $k$ costs about $2(n-k)^2$ operations, and $\sum_k2(n-k)^2\approx\frac23n^3$. Back substitution is $n^2$. Gauss-Jordan costs about $n^3$, 50 % more, so it is not used to solve a system, but it is comfortable by hand and for the inverse.

### Inverse and determinant
- $[A\mid I]\to[I\mid A^{-1}]$: it solves the $n$ systems $Ax=e_j$ at the same time.
- $\det A=(-1)^s\prod_ku_{kk}$, with $u_{kk}$ the pivots and $s$ the number of exchanges, because adding a multiple of a row does not change the [[Determinant]]. The definition by permutations would need $n!$ terms.

## Examples
**With partial pivoting.**
$$
\left(\begin{array}{ccc|c}1&-2&0.5&-5\\-2&5&-1.5&0\\-0.2&1.75&-1&10\end{array}\right)
$$
1. The largest of the first column is $-2$: exchange $R_1$ and $R_2$. With $m=-0.5$ and $m=0.1$:
$$
\left(\begin{array}{ccc|c}-2&5&-1.5&0\\0&0.5&-0.25&-5\\0&1.25&-0.85&10\end{array}\right)
$$
2. $1.25>0.5$: exchange $R_2$ and $R_3$. With $m=0.4$ the last row is $(0,0,0.09\mid-9)$.
3. $x_3=-100$, $x_2=\frac{10+0.85(-100)}{1.25}=-60$, $x_1=\frac{0-5(-60)+1.5(-100)}{-2}=-75$.

**In Python.**
```python
import numpy as np

def gauss(A, b):
    A = np.array(A, float); b = np.array(b, float); n = len(b)
    for k in range(n - 1):
        p = k + np.argmax(abs(A[k:, k]))          # partial pivoting
        if A[p, k] == 0:
            raise ValueError("singular matrix")
        A[[k, p]], b[[k, p]] = A[[p, k]], b[[p, k]]
        for i in range(k + 1, n):
            m = A[i, k] / A[k, k]
            A[i, k:] -= m * A[k, k:]
            b[i] -= m * b[k]
    if A[-1, -1] == 0:
        raise ValueError("singular matrix")
    x = np.zeros(n)
    for i in reversed(range(n)):
        x[i] = (b[i] - A[i, i+1:] @ x[i+1:]) / A[i, i]
    return x

print(gauss([[1, -2, .5], [-2, 5, -1.5], [-.2, 1.75, -1]], [-5, 0, 10]))
# [ -75.  -60. -100.]
```
With rounding, a singular matrix rarely gives an exact 0. In practice one looks at the [[Condition Number]].

## See also
[[System of Linear Equations]], [[LU Factorization]], [[Matrix Operations]], [[Determinant]], [[Condition Number]], [[Jacobi and Gauss-Seidel Methods]]
