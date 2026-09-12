# Narval

Narval is a statically typed language with a native compiler built on MLIR and LLVM. Programs are
compiled ahead of time into a single binary, there is no garbage collector, and a program can
also be built freestanding — without libc and without the runtime — for bare metal or a
hypervisor.

This wiki is a path, not a reference dump: it starts at the smallest program you can write and
builds up. Each page ends with a link to the next one.

## Build the compiler

    cd build && cmake .. && make Narval -j1
    ./build/narval --help

The target is capitalised (`make Narval`), and `-j1` is deliberate on small machines: the
runtime is embedded as a generated blob, so touching runtime C code rebuilds a large translation
unit.

## The path

**Basics** — write, run and read a program.

- [01 Getting Started](01-Getting-Started) — a first program, the command line, the test runner.
- [02 Language Basics](02-Language-Basics) — values, control flow, functions, and the syntax
  rules that bite.
- [03 Types](03-Types) — the numeric types and their widths, and the conversions between them.

**Core** — the parts every real program uses.

- [04 Collections](04-Collections) — arrays, vectors, maps, tuples, and strings.
- [05 Ownership](05-Ownership) — what is copied, what is shared, and when a value is dropped.
- [06 Attributes and derive](06-Attributes-and-derive) — `@[derive(...)]` and the attributes the
  compiler acts on.

**Advanced** — where the compiler starts doing work for you.

- [07 Tensors](07-Tensors) — `Tensor<T, [dims]>`, element-wise loops, and the shape the tensor
  path can lower.
- [08 Tensors and SIMD](08-Tensors-and-SIMD) — `@[vectorize]` and the code it produces.
- [09 Concurrency](09-Concurrency) — `spawn`, channels, and `par_for`.
- [10 Comptime](10-Comptime) — code that runs while the program is being compiled.

**Systems** — where Narval stops assuming an operating system.

- [11 Freestanding](11-Freestanding) — `@[no_std]`, the entry point, and the heap.
- [12 Tooling](12-Tooling) — compiler flags, IR dumps, and the diagnostic codes.

**Reference**

- [13 Status](13-Status) — what exists, what is refused, and what is not there yet, with dates.

## How this wiki is kept true

Two rules, and they are the only thing standing between a wiki and a pile of plausible lies:

1. **Every code block is run** through `./build/narval` before the page is published. If it does
   not compile, it does not go in.
2. **Every "not supported" claim lives in [13 Status](13-Status) with the date it was checked.**
   Prose does not carry limits; the table does. When a limit is lifted, one row goes away.

## Adding a page

The wiki is a git repository (`narval.wiki.git`), so a page is a markdown file. To add one:

1. Create `<NN>-<Page-Name>.md`, following the template below.
2. Add one line to `_Sidebar.md` in the right level.
3. Run every code block in it. Fix the ones that do not compile.
4. If the page changes what the language can do, update [13 Status](13-Status) and its date.

### Page template

    # Page Name

    One line: what this page resolves.

    ## What you will learn

    - ...

    ## <sections>

    ## Verify it yourself

    The runnable blocks, and how they were run.

    ## Pitfalls

    - ...

    ## Next

    -> [NN+1 Next Page](NN-Next-Page)

Keeping the shape identical from page to page is what makes the wiki extendable: a new page is a
shape to fill, not a decision to make.
