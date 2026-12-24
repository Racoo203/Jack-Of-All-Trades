---
title: "C++ Compilation Process"
domain: "Computer Science & Data Engineering"
course: "C++ Programming"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Structured programming in compiled languages"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 syllabus 1.1-1.2; TC1033 slides on classes (interface and implementation files); cppreference.com, Phases of translation"
tags: [cpp-programming, compilers]
---
## Definition
**Compiling** translates source code into machine code before the program runs. An interpreted language such as Python translates while it runs. In C++ the translation has four stages:

| Stage | Input | What it does | See it with |
|---|---|---|---|
| Preprocessing | `.cpp` and its headers | pastes each `#include`, expands macros | `g++ -E a.cpp` |
| Compilation | one translation unit | checks types, optimises, writes assembly | `g++ -S a.cpp` |
| Assembly | assembly | writes an object file with machine code | `g++ -c a.cpp` |
| Linking | all object files and libraries | joins them and resolves names | `g++ a.o b.o -o app` |

A **translation unit** is one `.cpp` file after its headers have been pasted in. Each is compiled without knowing about the others.

## Properties
### Structure of a program
```cpp
#include <iostream>        // declarations from the standard library

int main() {               // the program starts here
    std::cout << "Hello\n";
    return 0;              // 0 tells the system that everything went well
}
```

### Declaration and definition
A **declaration** gives a name and its type. A **definition** also gives the body or the storage. To compile a call, the declaration is enough. To link it, the definition must exist exactly once.

This is why a class is split in two files:
- `Clock.h`, the interface: the declaration of the class, included by everybody who uses it;
- `Clock.cpp`, the implementation: the bodies of the methods, which begins with `#include "Clock.h"`.

If only the implementation changes, the client code does not have to be recompiled, only linked again. See [[Encapsulation]].

### Include guards
A header can reach the same translation unit by two paths, and defining a class twice is an error. The guard makes the second copy empty:
```cpp
#ifndef MOVIE_H
#define MOVIE_H
class Movie { /* ... */ };
#endif
```

> [!warning] The two names must be identical
> With `#ifndef PELICULA_H` followed by `#define PElICULA_H` (one lowercase letter), the guard never closes. The file works while it is included once, and fails with *redefinition of class* the first time it is included twice. `#pragma once` avoids the name, and the main compilers accept it, although it is not in the standard.

### Which stage failed
<!-- ADDED: canonical, not in source notes -->
| Message | Stage | Usual cause |
|---|---|---|
| `No such file or directory` | preprocessing | wrong path in `#include` |
| `was not declared in this scope` | compilation | missing header, or a typo |
| `undefined reference to ...` | linking | declared but never defined, or its `.cpp` was not given to the linker |
| `multiple definition of ...` | linking | a function body in a header without `inline` |
| Segmentation fault | none, it is running | invalid memory access, see [[Pointers]] |

### Compiled or interpreted
<!-- ADDED: canonical, not in source notes -->
A compiler finds type errors before any user does, and the result runs without the translator. The price is a build step and one executable per platform. Python's flexibility comes from deciding types at run time, which is also why the same loop is usually much slower there.

## Examples
Three files, compiled separately and then linked:
```bash
g++ -std=c++17 -Wall -Wextra -c Clock.cpp    # creates Clock.o
g++ -std=c++17 -Wall -Wextra -c main.cpp     # creates main.o
g++ Clock.o main.o -o clock                  # links
./clock
```
`-Wall -Wextra` turns on warnings. They catch many errors of the next notes, such as a variable used without a value.

## See also
[[C++ Functions]], [[Class and Object]], [[Encapsulation]], [[Coding Standards]], [[Git and GitHub Workflow]]
