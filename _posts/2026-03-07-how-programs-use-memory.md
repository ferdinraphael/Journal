---
title: "How Programs Use Memory"
date: 2026-03-07
tags:
  - systems
  - programming
  - computer-science
  - memory
  - stack
  - heap
categories:
  - development
series: "Understanding Memory"
---

At runtime, every program requires two fundamental resources: **compute power and memory**. Compute power is primarily provided by the CPU (and sometimes GPUs or other accelerators), while memory is typically provided by RAM.

While both are essential, memory plays a particularly important role because it determines how programs store data, manage state, and access information efficiently during execution. 

Many programming behaviours become easier to reason about once we understand how programs actually use memory.

Every running program relies on memory to store three kinds of information:
1. **Instructions** — the code that the CPU executes
2. **Data** — variables and program state 
3. **Execution state** — information needed while the program is running

When a program starts, the operating system creates a process and assigns it a private region of memory called the **process address space**.

This is virtual memory, meaning the addresses the program sees are not real physical RAM addresses. The operating system and hardware translate these virtual addresses into physical RAM locations. 

This address space is organized into several regions, each serving a different purpose during program execution.

Understanding how this memory is organized is essential for explaining how programs store variables, call functions, and allocate data dynamically. 

## Memory at the lowest level
At the hardware level, memory is simply a long sequence of bytes. Each byte in this sequence has a unique number called an **address**, which allows the CPU to read and write data at specific locations.

For example:

| Address |  Value   |
| ------- | -------- |
| 1000    | 00000101 |
| 1001    | 11100010 |
| 1002    | 00000001 |

Programs interact with memory by **reading and writing values at specific addresses**. 
Conceptual example:
```
write value 5 to address 1000
read value from address 1000
```

A **variable** is simply a name associated with a memory location. The CPU itself does not understand variable names — it only understands **addresses and values**.

Variable names are an abstraction provided by programming languages. During compilation or execution, they are translated into the actual memory addresses or offsets that the CPU uses. 
In other words, when a program accesses a variable, it is ultimately reading from or writing to a specific memory address.

## What Happens When You Create a Variable? 
Example:
```
x = 10
```

Conceptually the system:
- reserves memory
- stores the value 10
- associates the name `x` with that address

Example memory representation:
```
Address 1040 → 10
Name: x
```
Again, the CPU only cares about the address and stored value.

## The memory layout of a running program
Most operating systems organize the memory of a running program into several logical regions.
```
High Memory Addresses
+---------------------------+
|           Stack           |
|     (function frames)     |
|        ↓ grows down       |
+---------------------------+
|                           |
|         Free Space        |
|                           |
+---------------------------+
|        ↑ grows up         |
|           Heap            |
|   (dynamic allocations)   |
+---------------------------+
|     Global / Static       |
|           Data            |
+---------------------------+
|        Program Code       |
|        (Text Segment)     |
+---------------------------+
Low Memory Addresses
```
Each region has a specific purpose. Understanding these regions helps explain how programs store data, manage function calls, and allocate memory dynamically.

### Program Code (Text Segment) 
This region stores the machine instructions that the CPU executes.

Conceptual example:
```
LOAD A
ADD B
STORE C
```

Characteristics:
- usually read-only
- loaded when the program starts
- may be shared between processes

The CPU reads instructions from this region sequentially during program execution.

### Global and Static Data
This region stores variables that exist for the entire lifetime of the program.
 
Examples:
- configuration settings
- lookup tables
- global counters

These variables are created when the program starts and remain until it exits.

In most systems, this area is divided into two subsections. 

#### Data segment (`.data`)
The data segment stores initialized global and static variables — variables that have an explicit value assigned in the program.

Example:
```
int counter = 10;
static int limit = 100;
```

Because these variables already have values, the executable file stores those values. When the program starts, the operating system loads them into memory exactly as defined. 

#### BSS segment (`.bss`)
The BSS segment stores uninitialized global and static variables.

Example:
```
int total;
static int buffer[1024];
```

These variables do not have explicit values in the source code, so the executable does not need to store their contents. Instead, the operating system simply allocates memory and initializes it to zero when the program starts.

Separating `.data` and `.bss` makes executables smaller, because large uninitialized variables do not need to be stored inside the program file.

Both .data and .bss exist for the entire lifetime of the program, unlike stack variables (which exist per function call) or heap allocations (which exist until freed).

### The Stack 
Every time a function is called, the program temporarily needs space to store parameters, local variables, and the return location. The stack is designed specifically to handle this pattern efficiently.

The stack stores temporary information about function calls. Each time a function is called, the program creates a stack frame.

Example call sequence:
```
main()
   calculate()
         multiply()
```
         
Stack representation:
```
Top of Stack
+-----------+
| multiply  |
+-----------+
| calculate |
+-----------+
| main      |
+-----------+
```

Each frame typically contains:
- function parameters
- local variables
- return address
- saved CPU registers

On most modern architectures, the stack grows downward. Each function call pushes a new frame onto the top of the stack.

When the function finishes, the stack frame is automatically removed. This follows the *Last-In-First-Out (LIFO)* rule.

### The Heap
The heap stores data whose lifetime is not tied to a specific function call.

Examples:
- objects
- dynamic arrays
- linked data structures
- runtime allocations

Conceptual example:
```
allocate 100 bytes
store data
use later
release memory
```

In most systems, the heap grows upwards in memory. Unlike the stack, heap memory must be managed either explicitly by the program or automatically by a runtime system such as a garbage collector.

## Stack Grows Down and Heap Grows Up
In most systems:
- the heap grows upward
- the stack grows downward

```
High Memory
+------------+
|   Stack    |
|     ↓      |
|            |
|   Free     |
|   Space    |
|            |
|     ↑      |
|    Heap    |
+------------+
Low Memory
```

This design allows both regions to grow toward each other, making efficient use of memory.

The operating system cannot predict in advance:
- how many objects will be allocated
- how deep function calls will go

If the heap and stack grow into each other, the program runs out of memory and the operating system typically terminates the process.

Allowing both regions to grow dynamically avoids wasting memory.

## Why the Stack is Faster than the Heap
Both stack and heap live in the same RAM, but they represent two different strategies for managing lifetime and allocation.

### Stack Allocation
The stack uses a simple pointer called the stack pointer.

Allocating memory:
```
SP = SP - frame_size
```

Freeing memory:
```
SP = SP + frame_size
```

This requires very few CPU instructions, making stack allocation extremely fast.

### Heap Allocation
Heap memory must handle allocations in any order.

Example:
```
allocate A
allocate B
allocate C
free B
```

Memory becomes fragmented:
```
[A][free][C]
```

The memory allocator must:
- search for free blocks
- split or merge memory regions
- maintain internal bookkeeping structures

This makes heap allocation significantly more complex.

## Memory Lifetime

Different memory regions have different lifetimes.

| Memory Area | Lifetime                         |
| ----------- | -------------------------------- |
| Code        | entire program                   |
| Global data | entire program                   |
| Stack       | until function returns           |
| Heap        | until freed or garbage-collected |



Programming languages do not redefine how memory works.
Instead, they provide abstractions on top of a memory model that ultimately exists at the level of the operating system and hardware.

Understanding how programs organize memory helps explain many behaviors seen in programming languages.

![views](https://hits.sh/ferdinraphael.github.io/Journal/development/2026/03/07/how-programs-use-memory.svg?style=flat-square&label=views)