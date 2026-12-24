---
title: "Pass by Value and Pass by Reference"
domain: "Computer Science & Data Engineering"
course: "C++ Programming"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Structured programming in compiled languages"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 material repository, Paso de parámetros; TC1033 slides, one-dimensional arrays; C++ Core Guidelines, F.15-F.21"
tags: [cpp-programming]
---
## Definition
There are two ways to connect the argument of a call with the parameter of a [[C++ Functions|function]]:
- **By value**, `void f(int x)`: the parameter is a new variable with a *copy* of the argument. Changing it does not affect the caller.
- **By reference**, `void f(int& x)`: the parameter is *another name* for the argument. Changing it changes the caller's variable.

## Properties
### Which one to use
| Purpose | Write | Because |
|---|---|---|
| Read a small value (`int`, `double`) | `T x` | copying is as cheap as a reference |
| Read a large object (`string`, `vector`, a class) | `const T& x` | no copy, and the compiler forbids changes |
| Modify the caller's variable | `T& x` | changes are seen outside |
| "There may be no object" | `T* x` | a pointer (see [[Pointers]]) can be `nullptr`, a reference cannot |
| Produce a result | `return` | clearer than an output parameter |

### `const` in both directions
A `const T&` accepts temporary values, such as the result of `a + b`; a `T&` does not. And on a `const` object only `const` methods can be called, so a getter that is not marked `const` cannot be used through `const T&`. See [[Encapsulation]].

### Arrays are not copied
An [[C++ Arrays|array]] passed to a function is seen by the function as the original, so changes do reach the caller. Usually this is explained as "arrays are passed by reference".
<!-- ADDED: canonical, not in source notes -->
Exactly, what is passed is a *pointer to the first element, by value*. That is why the function does not know the size and needs it as another parameter. `std::vector` and `std::array` do follow the general rule, and are copied when passed by value.

### Slicing
<!-- ADDED: canonical, not in source notes -->
Passing an object of a derived class by value to a parameter of the base class copies only the base part. The rest is *sliced* off, and [[Polymorphism]] is lost. Pass by reference or by pointer.

### Never return a reference to a local variable
<!-- ADDED: canonical, not in source notes -->
The variable is destroyed when the function returns, and the reference is left without an object (*dangling*). Return by value; the compiler usually removes the copy.

### Python does something else
In Python every parameter is a new name bound to the same object. The class rule "simple types by value, lists by reference" describes the visible effect: integers and strings cannot be changed, so `x = x * 2` rebinds the local name, while `v[0] = 1` changes the shared list. The exception to the rule is `v = [1]` inside the function, which does *not* affect the caller's list.

## Examples
```cpp
#include <iostream>
#include <string>

void swapCopy(int a, int b) { int t = a; a = b; b = t; }
void swapRef(int& a, int& b) { int t = a; a = b; b = t; }
void doubleAll(int v[], int n) { for (int i = 0; i < n; i++) v[i] *= 2; }
size_t length(const std::string& s) { return s.size(); }

int main() {
    int x = 1, y = 2;
    swapCopy(x, y); std::cout << x << " " << y << "\n";
    swapRef(x, y);  std::cout << x << " " << y << "\n";
    int v[3] = {10, 50, 100};
    doubleAll(v, 3);
    std::cout << v[0] << " " << v[1] << " " << v[2] << "\n";
    std::cout << length("temporary") << "\n";
}
```
Output:
```text
1 2
2 1
20 100 200
9
```

## See also
[[C++ Functions]], [[Pointers]], [[C++ Arrays]], [[Virtual Memory Model]]
