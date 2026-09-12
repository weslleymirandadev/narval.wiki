# Narval

Narval is a statically typed language with a native compiler built on MLIR and LLVM. Programs are
compiled ahead of time into a single binary, there is no garbage collector, and a program can also
be built freestanding — without libc and without the runtime.

The pages are numbered in reading order. Each one covers a group of the language's constructs:

| | Page | What it covers |
|---|---|---|
| 01 | [Getting Started](01-Getting-Started) | the smallest program, the command line, looking inside the compiler |
| 02 | [Control Flow](02-Control-Flow) | `if` `elif` `else` `match` `for` `while` `forever` `break` `continue` `return` |
| 03 | [Functions](03-Functions) | `def` `return` `mut`, parameters, and closures |
| 04 | [Operators](04-Operators) | arithmetic, comparison, logic, bits, ranges, `@`, compound assignment |
| 05 | [Values and Types](05-Values-and-Types) | `true` `false` `None` `_`, the widths, and every conversion |
| 06 | [Collections](06-Collections) | arrays, vectors, maps, tuples, slicing, list comprehension |
| 07 | [Classes](07-Classes) | fields, methods, visibility, inheritance, interfaces |
| 08 | [Errors](08-Errors) | `try` `catch` `finally` `throw` `err` `or` `propagate` `None` |
| 09 | [Enums](09-Enums) | `enum` and its values |
| 10 | [Modules and FFI](10-Modules-and-FFI) | `import` `from` `as`, `extern`, `defer`, inline assembly |
| 11 | [Concurrency](11-Concurrency) | `async` `await`, `spawn` `wait`, channels, `par_for` |
| 12 | [Comptime](12-Comptime) | `comptime`, `inline`, and code that runs while compiling |
| 13 | [Macros](13-Macros) | macro calls and the standard library's macro system |
| 14 | [Tensors](14-Tensors) | `Tensor<T, [dims]>`, element access, broadcasting, SIMD |
| 15 | [GPU](15-GPU) | `gpu_launch` and the grid/block/thread builtins |
| 16 | [Reflection](16-Reflection) | the type AST, `parse`, `json`, `stringify` |
| 17 | [Ownership](17-Ownership) | reference counting, drops, `--explain-ownership` |
| 18 | [Attributes](18-Attributes) | `@[derive]`, `@[no_std]`, `@[vectorize]`, `@[optimize]` |
| 19 | [Standard Library](19-Standard-Library) | `strings`, `file`, `sqlite`, `grammar` |
| 20 | [Tooling](20-Tooling) | the IR stages, the flags, the test format, the diagnostics |
| 21 | [Freestanding](21-Freestanding) | `@[no_std]`, the entry point, the heap without libc |
