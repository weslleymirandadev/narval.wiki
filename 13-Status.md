# Status

What the language does, what it refuses, and what is not there yet. Claims about **absence** live
here and only here, each with the date it was checked — so lifting a limit means deleting a row,
not rewriting prose across the wiki.

**Checked: 2026-09-12, against the compiler built that day.**

How to re-check: every row below names what to run. If the output differs, the row is stale.

## Language

| Feature | State | How it was checked |
| --- | --- | --- |
| `def` with typed parameters and return | works | `def twice(x: int): int { return x * 2; }` returns 42 |
| Closures `|x: int|: int { ... }` | works | assigned, called, returns 42 |
| Zero-parameter closure `| |` | works | `spawn(| | { ... })` runs |
| `if` / `else`, `while` | works | branch and counter examples in [02](02-Language-Basics) |
| `for i in a..b` (range, end-exclusive) | works | `0..3` prints 0, 1, 2 |
| Strings and `len` | works | `len("narval")` is 6 |
| `int` is 64-bit | works | 10000000000 round-trips |
| Numeric widths `int32/int64/float32/float64()` | works | conversions and the dtype table |
| `int32` and `int64` do not unify | by design | the width is part of the type; a mismatch is an error, not a silent conversion |

## Collections

| Feature | State | How it was checked |
| --- | --- | --- |
| Array literal `{1, 2, 3}` | works | built and indexed |
| Map literal `{k: v}` | works | — |
| Vector literal `[1, 2]` | works | — |
| Iterating an array with `for x in a` | **buggy** | `{10, 20, 30}` iterates 10, 20 — the last element is skipped |

## Tensors

| Feature | State | How it was checked |
| --- | --- | --- |
| `Tensor<float, [N]>`, `zeros` / `ones` / `tolist` | works | element-wise examples |
| Multi-index `t[i, j]` | works | row-major on rank 2 and 3 |
| Element-wise loop over a float tensor | works | no annotation needed |
| Loop value derived from the index | works | `a[i] = float(i) * 2.0` |
| `@[vectorize]` | works, SIMD | `<2 x double>` and `addpd` in the LLVM IR |
| Integer tensors | works | element access is dtype-aware |
| Views / slicing / transpose without a copy | **not yet** | transpose copies today |

## Concurrency

| Feature | State | How it was checked |
| --- | --- | --- |
| `spawn` / `wait` | works | a closure runs on another thread |
| Closure capturing a tensor and writing it in a loop | works | the worker-to-result pattern |
| `chan` / `send` / `recv` | works | `send(c, 42)` then `recv(c)` is 42 |
| `par_for(body, total)` | works | chunks over `[0, total)`, invoked as `(start, end)` |
| `@[optimize(parallelize)]` | **not implemented**, refused with CE004 | the attribute was collected and never consumed |
| `@[optimize(unroll=N)]` | **refused** | the count never reaches LLVM's unroller |

## Attributes

| Feature | State | How it was checked |
| --- | --- | --- |
| `@[derive(eq, ord, hash, debug, clone, json, from_json)]` | works | one generator per capability |
| `@[vectorize]` | works | see Tensors |
| `@[no_std]` | works | freestanding programs |

## Known issues

| Issue | Found | Effect |
| --- | --- | --- |
| `for x in array_literal` skips the last element | 2026-09-12 | wrong results, no diagnostic |
| A tensor's buffer, shape and strides are never freed | pre-existing | a leak; the dealloc cannot land before the tensor's reference is fixed |
| Annotated `@[optimize(parallelize)]` at module scope | 2026-09-12 | not reached at all: the attribute walk covers top-level statements, and the hint would need a closure there, which the language prohibits |

## Next

-> [Home](Home)
