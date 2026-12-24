---
title: "C++ Arrays"
domain: "Computer Science & Data Engineering"
course: "C++ Programming"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Structured programming in compiled languages"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 slides, one-dimensional arrays and arrays of objects; TC1033 homework on structured data; cppreference.com, std::array and std::vector"
tags: [cpp-programming]
---
## Definition
An **array** is a group of consecutive memory positions with one name and one type. `int a[8];` reserves 8 integers, `a[0]` to `a[7]`. The length must be a constant known at compile time.

## Properties
### Access is $O(1)$
Because the elements are contiguous and of equal size $s$,
$$
\operatorname{address}(a[i])=\operatorname{address}(a[0])+i\,s .
$$
One multiplication and one addition reach any element. It also explains why the first index is 0: it is the distance from the start.

### Matrices are stored by rows
`int m[R][C];` is one block of $R\,C$ integers, and $m[i][j]$ is at position $iC+j$. Therefore a function needs the number of columns in the parameter type, `int m[][C]`. Going through a matrix by rows is faster than by columns, because neighbours in memory arrive together in the cache; see [[Virtual Memory Model]].

### No bounds are checked
`a[8]` compiles. Reading or writing there is undefined behaviour: it may give garbage, damage another variable or stop the program. The programmer must guarantee $0\le i<n$, above all when `i` comes from the user or from a file.

### In a function the size is lost
An array passed as an argument becomes a [[Pointers|pointer]] to its first element. The function can modify the original and does not know its length, so the length goes as another parameter. See [[Pass by Value and Pass by Reference]].

### Initial values
`int a[5] = {1, 2};` completes with zeros. `int a[5];` as a local variable holds garbage. In an **array of objects**, `Rectangle r[3];`, each element is built with the default [[Constructor and Destructor|constructor]], so the class must have one.

### Choosing a container
<!-- ADDED: canonical, not in source notes -->
| | `T a[N]` | `std::array<T, N>` | `std::vector<T>` |
|---|---|---|---|
| Size | fixed at compile time | fixed at compile time | changes while running |
| Knows its size | no, once passed to a function | `size()` | `size()` |
| Copies with `=` | no | yes | yes |
| Checked access | no | `at(i)` | `at(i)` |
| Where the elements are | in place | in place | on the heap |

`std::vector` is the normal choice; it is a [[Dynamic Array]]. This also answers a common question: `Fraction m[a][b]` with `a` and `b` read at run time is not standard C++. Use `std::vector<std::vector<Fraction>> m(a, std::vector<Fraction>(b));`.

### Strings
A `std::string` behaves like an array of characters: `s.size()`, `s[i]`, `s.substr(start, length)`, `s + t`, `s.find("x")`.

## Examples
Largest value and its position, starting from the first element. Starting from 0 would fail if every value were negative.
```cpp
#include <iostream>
#include <string>
#include <vector>

int main() {
    int a[8] = {18, 45, 0, 9, 123, -3, 48, 333};
    int best = 0, sum = 0;
    for (int i = 0; i < 8; i++) {
        sum += a[i];
        if (a[i] > a[best]) best = i;
    }
    std::cout << "largest " << a[best] << " at " << best << ", mean " << sum / 8.0 << "\n";

    int m[2][3] = {{1, 2, 3}, {4, 5, 6}};
    std::cout << *(&m[0][0] + 1 * 3 + 2) << " " << m[1][2] << "\n";

    int rows = 2, cols = 3;
    std::vector<std::vector<int>> v(rows, std::vector<int>(cols, 7));
    std::cout << v.size() << "x" << v[0].size() << "\n";

    std::string s = "Hola";
    std::cout << s.size() << " " << s.substr(0, 3) << "\n";
}
```
Output:
```text
largest 333 at 7, mean 71.625
6 6
2x3
4 Hol
```

## See also
[[Dynamic Array]], [[Pointers]], [[List]], [[C++ Control Structures]], [[Object Composition]]
