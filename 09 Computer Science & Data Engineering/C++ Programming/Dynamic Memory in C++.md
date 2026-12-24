---
title: "Dynamic Memory in C++"
domain: "Computer Science & Data Engineering"
course: "C++ Programming"
course_code: "TC1030"
course_name: "Object-Oriented Programming"
course_unit: "Pointers"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's streaming catalogue project (vector of base pointers, new and delete); cppreference.com, new expression and Smart pointers; C++ Core Guidelines, R.1-R.11"
tags: [cpp-programming, memory]
---
## Definition
A local variable lives on the stack and dies with its block. **Dynamic memory** is requested on the heap while the program runs, and lives until it is freed:
```cpp
Movie* p = new Movie("Alien", 117);   // reserve memory and call the constructor
delete p;                             // call the destructor and free the memory
int* v = new int[n];                  // n known only at run time
delete[] v;                           // arrays use the form with brackets
```
It is needed when the size or the type of the objects is known only at run time, or when an object must outlive the function that created it. See [[Virtual Memory Model]].

## Properties
### One `delete` for each `new`
| Error | What it is | Result |
|---|---|---|
| Memory leak | a `new` without its `delete` | the program uses more and more memory |
| Double free | the same address freed twice | undefined behaviour |
| Use after free | using the object after `delete` | undefined behaviour |
| Wrong form | `delete` on something from `new[]` | undefined behaviour |

Leaks appear even in careful code, because a `return` or an [[Exception Handling in C++|exception]] between the two lines skips the `delete`.

### RAII
<!-- ADDED: canonical, not in source notes -->
*Resource acquisition is initialisation*: let an object own the resource, acquire it in the constructor and release it in the [[Constructor and Destructor|destructor]]. A local object is always destroyed when its block ends, also when an exception passes through, so the resource is always released. `std::vector`, `std::string` and `std::ifstream` work this way.

### Smart pointers
<!-- ADDED: canonical, not in source notes -->
They apply RAII to one object. In `<memory>`:

| Type | Owner | Notes |
|---|---|---|
| `std::unique_ptr<T>` | exactly one | cannot be copied, only moved; costs the same as a raw pointer |
| `std::shared_ptr<T>` | several, with a counter | frees the object when the counter reaches 0 |
| `std::weak_ptr<T>` | none | observes a shared object; breaks cycles |
| `T*` | none, by convention | observes without freeing |

Two objects that hold a `shared_ptr` to each other never reach 0, so they leak. One of the two must be a `weak_ptr`.

In modern C++ `new` and `delete` seldom appear outside a library: first a local object, then a `std::vector`, then a `std::unique_ptr`.

### Freeing through a base pointer
If objects of derived classes are deleted through a `Base*`, the base class needs a virtual destructor. Without it the behaviour is undefined, also when the derived class adds nothing. The reason is in [[Polymorphism]].

### Finding the errors
<!-- ADDED: canonical, not in source notes -->
`g++ -g -fsanitize=address,undefined` stops at the first invalid access and lists the leaks at the end. `valgrind ./app` does something similar without recompiling, more slowly.

## Examples
The counter shows that both ways free the three objects. Only the first needs somebody to remember it.
```cpp
#include <iostream>
#include <memory>
#include <vector>

struct Item {
    static int alive;
    Item() { alive++; }
    ~Item() { alive--; }
};
int Item::alive = 0;

int main() {
    std::vector<Item*> raw;
    for (int i = 0; i < 3; i++) raw.push_back(new Item());
    std::cout << Item::alive << " ";
    for (Item* p : raw) delete p;
    std::cout << Item::alive << "\n";

    {
        std::vector<std::unique_ptr<Item>> owned;
        for (int i = 0; i < 3; i++) owned.push_back(std::make_unique<Item>());
        std::cout << Item::alive << " ";
    }                                    // the vector dies, and frees its items
    std::cout << Item::alive << "\n";
}
```
Output:
```text
3 0
3 0
```

## See also
[[Pointers]], [[Constructor and Destructor]], [[Polymorphism]], [[Dynamic Array]], [[Virtual Memory Model]]
