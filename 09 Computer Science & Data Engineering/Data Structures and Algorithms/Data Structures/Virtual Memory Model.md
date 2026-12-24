---
title: "Virtual Memory Model"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Data Structures"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, ch. 10; Bryant & O'Hallaron, Computer Systems, ch. 9"
tags: [data-structures-algorithms]
---
## Definition
The Virtual Memory Model is a model that describes how an operating system organizes and presents physical memory to each program. Instead of working directly with the physical memory, each process receives a job that looks like a continuous block. Inside this space, there is:
1. The code segment: saves the code instructions
2. The data segment: saves the global and static variables
3. The stack, which saves local variables and function calls. Grows downwards.
4. The heap: grows upwards and dynamically saves created data.

## Properties
### Stack and heap
<!-- ADDED: canonical, not in source notes -->
| | Stack | Heap |
|---|---|---|
| Holds | parameters, local variables, return addresses | data created at run time |
| Who frees it | automatic, when the function returns | the programmer, or a garbage collector |
| Cost of reserving | move one pointer | search for a free block |
| Size | small and fixed (often a few MB) | limited by the system |
| Typical failure | overflow, by recursion that is too deep | leaks and fragmentation |

The segment called *stack* works as a [[Stack]]. The *heap* segment has nothing to do with the [[Binary Heap]].

### From virtual to physical
<!-- ADDED: canonical, not in source notes -->
Virtual memory is divided into **pages** (commonly 4 KB). A **page table** for each process gives the physical frame of each page. This provides:
- **isolation**: a process cannot name the memory of another;
- **contiguity**: consecutive virtual pages may be anywhere in physical memory;
- **more memory than there is**: unused pages go to disk, and come back on a *page fault*, which is very slow.

### Locality
<!-- ADDED: canonical, not in source notes -->
Memory is loaded into the cache in lines of about 64 bytes. Scanning an array of 8-byte numbers brings 8 of them per line, while each node of a [[Linked List]] may need its own access. Both scans are $O(n)$, with very different constants.

## Examples
<!-- ADDED: canonical, not in source notes -->
```c
int counter = 0;                    /* data segment */
int main(void) {                    /* the instructions: code segment */
    int n = 10;                     /* stack */
    int *v = malloc(n * sizeof(int));  /* v on the stack, the 10 integers on the heap */
    free(v);
    return 0;
}
```

## See also
[[Linked List]], [[Stack]], [[Dynamic Array]], [[List]], [[Pointers]], [[Dynamic Memory in C++]]
