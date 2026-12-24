---
title: "Pointers"
domain: "Computer Science & Data Engineering"
course: "C++ Programming"
course_code: "TC1030"
course_name: "Object-Oriented Programming"
course_unit: "Pointers"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1030 module on pointers; TC1030 slides on polymorphism (address-of, indirection, arrow); cppreference.com, Pointer declaration"
tags: [cpp-programming, memory]
---
## Definition
A **pointer** is a variable whose value is a memory address. `int* p` holds the address of an `int`.

| Operator | Reads as | Example |
|---|---|---|
| `&x` | address of `x` | `int* p = &x;` |
| `*p` | the object that `p` points to | `*p = 7;` changes `x` |
| `p->m()` | member of the object pointed to | the same as `(*p).m()` |
| `nullptr` | points to nothing | `if (p != nullptr)` |

In a declaration the `*` belongs to the name and not to the type: `int *p, q;` declares a pointer and an integer.

## Properties
### Pointer arithmetic
Adding $k$ to a `T*` moves $k$ *elements*, not $k$ bytes:
$$
\operatorname{address}(p+k)=\operatorname{address}(p)+k\cdot\texttt{sizeof(T)} .
$$
In an [[C++ Arrays|array]] the name converts to a pointer to the first element, and `a[i]` is by definition `*(a + i)`. The difference of two pointers to the same array is the number of elements between them. Outside the array, the arithmetic is undefined, except for the position just after the last element, which may be computed but not read.

### Pointer or reference
| | Reference `T&` | Pointer `T*` |
|---|---|---|
| May be empty | no | yes, `nullptr` |
| Can change object | no, it is bound once | yes |
| Syntax to use it | like the variable | `*p`, `p->` |
| Arithmetic | no | yes |

Use a reference unless you need one of the abilities of a pointer. See [[Pass by Value and Pass by Reference]].

### `const` and pointers
<!-- ADDED: canonical, not in source notes -->
Read from right to left. `const int* p`: pointer to a constant integer; `*p` cannot be changed through `p`. `int* const p`: constant pointer; `p` always points to the same place.

### A pointer to the base class
A `Base*` may hold the address of an object of a derived class. This is what makes [[Polymorphism]] possible, and the most common use of pointers in the course.

### What goes wrong
<!-- ADDED: canonical, not in source notes -->
| Name | Cause | Prevention |
|---|---|---|
| Uninitialised pointer | `T* p; p->f();` | always give a value, `T* p = nullptr;` |
| Null dereference | `*p` with `p == nullptr` | check before use |
| Dangling pointer | the object was destroyed or freed | do not keep addresses of local variables |
| Out of bounds | `*(a + n)` | check the index |

All four are undefined behaviour. The program may even seem to work.

> [!warning] A search that finds nothing
> `Video* v;` followed by a loop that assigns `v` *if* the identifier matches leaves `v` with garbage when there is no match. Start with `nullptr` and check it after the loop.

## Examples
```cpp
#include <iostream>

int main() {
    int x = 5;
    int* p = &x;
    *p = 8;
    std::cout << x << " " << (p == &x) << "\n";

    int a[4] = {10, 20, 30, 40};
    int* q = a;
    std::cout << *(q + 2) << " " << a[2] << " " << (&a[3] - &a[0]) << "\n";

    double d[2] = {0, 0};
    std::cout << reinterpret_cast<char*>(d + 1) - reinterpret_cast<char*>(d) << " bytes\n";

    int sum = 0;
    for (int* r = a; r != a + 4; ++r) sum += *r;
    std::cout << sum << "\n";
}
```
Output:
```text
8 1
30 30 3
8 bytes
100
```

## See also
[[Virtual Memory Model]], [[Dynamic Memory in C++]], [[C++ Arrays]], [[Linked List]], [[Polymorphism]]
