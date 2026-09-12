# Narval

Narval is a statically typed language with a native compiler built on MLIR and LLVM. Programs are
compiled ahead of time into a single binary, there is no garbage collector, and a program can
also be built freestanding — without libc and without the runtime — for bare metal or a
hypervisor.

These pages are meant to be read in order. Each one assumes the one before it.

## Basics

- [Getting Started](01-Getting-Started) — the smallest program you can write, and how to run it.
- [Language Basics](02-Language-Basics) — values, control flow, functions, closures.
- [Types](03-Types) — the numeric types and their widths, and the conversions between them.

## Core

- [Collections](04-Collections) — arrays, vectors, maps, tuples, strings.
- [Ownership](05-Ownership) — what is copied, what is shared, and when a value is dropped.
- [Attributes and derive](06-Attributes-and-derive) — the attributes the compiler acts on.

## Advanced

- [Tensors](07-Tensors) — `Tensor<T, [dims]>`, element-wise loops, the shape they need.
- [Tensors and SIMD](08-Tensors-and-SIMD) — `@[vectorize]` and the code it produces.
- [Concurrency](09-Concurrency) — `spawn`, channels, `par_for`.
- [Comptime](10-Comptime) — code that runs while the program is compiled.

## Systems

- [Freestanding](11-Freestanding) — `@[no_std]`, the entry point, and the heap.
- [Tooling](12-Tooling) — compiler flags, IR dumps, diagnostic codes.
