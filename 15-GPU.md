# GPU

Narval reserves a GPU surface: five builtins, an `@[gpu]` attribute, and a set of MLIR dialect
operations for kernels. In this build none of it reaches a device. The front end knows the builtins
and type-checks calls to them; what it then emits is an ordinary call to a symbol that nothing
defines, so the program fails at the linker. This page documents the surface that exists, what a
call actually does, and the model the design intends.

## The builtins

The compiler's builtin table registers five GPU names: four read a launch's geometry, and the fifth
asks for a kernel to run.

| Builtin      | Signature                                                                       | Returns                                        |
|--------------|---------------------------------------------------------------------------------|------------------------------------------------|
| `gpu_launch` | `gpu_launch(kernel, grid_x, grid_y, grid_z, block_x, block_y, block_z, args...)` | `None`                                         |
| `grid_dim`   | `grid_dim(dim: str): int`                                                        | the grid extent along `dim`                    |
| `block_dim`  | `block_dim(dim: str): int`                                                       | the block extent along `dim`                   |
| `block_idx`  | `block_idx(dim: str): int`                                                       | the current block's index along `dim`          |
| `thread_idx` | `thread_idx(dim: str): int`                                                      | the current thread's index along `dim`         |

`gpu_launch` takes at least seven arguments — the kernel followed by three grid dimensions and three
block dimensions — and any further arguments are passed on to the kernel. Everything else takes
exactly one `str` and returns `int`.

## x, y, z

The axis is chosen by a string, not by a name or a field. `thread_idx("x")` asks for the x axis;
`"y"` and `"z"` are the other two. There is no builtin called `x`, `y` or `z` — those identifiers do
not exist — and the strings are what select the component.

## Calling one

```narval
write(thread_idx("x"));
```

```console
$ narval thread.nv
/usr/bin/ld: narval_nir_tmp_thread.o: in function `main.start':
thread.nv:(.text+0x16): undefined reference to `thread_idx'
collect2: error: ld returned 1 exit status
NIR: link failed
```

The checker accepts the call: `thread_idx` takes one `str` and returns `int`, and the argument is
checked like any other string — `thread_idx(5)` is reported as `expected 'str', got 'int64'`, and a
missing argument as `Function call argument count mismatch: expected at least 1, got 0`. Codegen
then emits a call to a function named `thread_idx`, which no runtime object defines, so the linker
reports the undefined reference and the build stops. `block_idx`, `block_dim` and `grid_dim` behave
the same way, one undefined symbol each:

```narval
write(block_idx("x"));
write(block_dim("x"));
write(grid_dim("x"));
```

```console
$ narval dims.nv
/usr/bin/ld: narval_nir_tmp_dims.o: in function `main.start':
dims.nv:(.text+0x19): undefined reference to `block_idx'
/usr/bin/ld: dims.nv:(.text+0x31): undefined reference to `block_dim'
/usr/bin/ld: dims.nv:(.text+0x49): undefined reference to `grid_dim'
collect2: error: ld returned 1 exit status
NIR: link failed
```

## The axis is not validated

`"x"`, `"y"` and `"z"` are a convention, not a rule. Any string reaches codegen:

```narval
write(thread_idx("q"));
```

```console
$ narval dim.nv
/usr/bin/ld: narval_nir_tmp_dim.o: in function `main.start':
dim.nv:(.text+0x16): undefined reference to `thread_idx'
collect2: error: ld returned 1 exit status
NIR: link failed
```

`"q"` is accepted at compile time and produces the same undefined symbol; nothing reports that it is
not an axis. (Checked 2026-09-12)

## `gpu_launch`

```narval
def add(a: int): None {
    write(a);
}

gpu_launch(add, 2, 1, 1, 4, 1, 1, 5);
```

```console
$ narval kernel.nv
loc("kernel.nv":5:13)warning: no value bound for 'add' here; it is only assigned inside a nested block. Using 0
/usr/bin/ld: narval_nir_tmp_kernel.o: in function `main.start':
kernel.nv:(.text+0x89): undefined reference to `gpu_launch'
collect2: error: ld returned 1 exit status
NIR: link failed
```

The argument count is enforced with its own wording — six arguments give
`Function 'gpu_launch' argument count mismatch: 7 to unlimited expected, got 6` — but the first
argument is not checked at all. A named function is not a value in Narval, so `add` is not resolved
as a kernel here; inside the call it is an unbound name, and the compiler warns that it is using `0`
in its place. An integer literal in that slot is accepted just as quietly. The call itself then
reaches codegen as an undefined `gpu_launch`.

## `@[gpu]`

The attribute the design uses to mark a kernel is not registered as one. The attributes the compiler
knows are `derive`, `vectorize`, `no_std` and `optimize`, and an unknown attribute name is ignored
(see [Attributes and derive](18-Attributes)), so `@[gpu]` changes nothing:

```narval
@[gpu]
def kern(): None {
    write(thread_idx("x"));
}
```

```console
$ narval attr.nv
/usr/bin/ld: narval_nir_tmp_attr.o: in function `kern':
attr.nv:(.text+0x1d01): undefined reference to `thread_idx'
collect2: error: ld returned 1 exit status
NIR: link failed
```

`kern` is compiled as an ordinary function, and its body hits the same missing `thread_idx`.

## The intended model

This is intent, not observed behaviour.

The design describes a kernel as a function carrying `@gpu(target: "cuda")`. For that function the
codegen would emit NVPTX instead of x86, generate a launch wrapper, and — for statically shaped
tensors — compute the grid and block sizes at compile time from the shape. The compiler would run
`llc -march=nvptx64`, embed the resulting PTX as a string in the binary, and the runtime would load
it with `cuModuleLoadData`. GPU offload is planned downstream of the unboxed numeric buffer that
tensors need, not of the current boxed values, because a kernel wants a contiguous array of numbers
rather than a web of references.

On the MLIR side the dialect already declares the operations: `narval.gpu_kernel`, `narval.gpu_launch`,
`narval.gpu_thread_id` and `narval.gpu_block_id`. `LowerGPUKernelsPass` rewrites a kernel to
`gpu.func` inside a `gpu.module` and a launch to `gpu.launch_func`, mapping `thread_idx` to
`gpu.thread_id` and `block_idx` to `gpu.block_id`. The pass is wired into the pipeline, and the CUDA
leg beyond it would be `ConvertGpuOpsToNVVMOps` followed by PTX emission. What is missing is the
step before all of that: nothing in the front end builds those operations from Narval source, which
is why the builtins fall through to plain calls instead of being lowered.

## Targets

The GPU targets are listed but not enabled. `--enabled-targets` reports both under "Known targets
not enabled in this LLVM" — `nvptx -> nvptx64-nvidia-cuda` and `amdgcn -> amdgcn-amd-amdhsa` — and
compiling for either fails before any GPU builtin matters:

```narval
write(1 + 1);
```

```console
$ narval --build=nvptx prog.nv
NIR: target error: unable to get target for 'nvptx64-nvidia-cuda', see --version and --triple.
```

## What exists today

Checked against the compiler on 2026-09-12.

- The five builtins are known to the checker, and calls to them are type-checked: `thread_idx`,
  `block_idx`, `block_dim` and `grid_dim` require one `str`, and `gpu_launch` requires at least seven
  arguments. `gpu_launch` accepts any number beyond seven.
- Nothing emits code for them. Each call becomes a call to an undefined symbol and the program fails
  at link with `undefined reference to 'thread_idx'` (or `block_idx`, `block_dim`, `grid_dim`,
  `gpu_launch`). `narval` then prints `NIR: link failed`.
- The axis string is not validated: `thread_idx("q")` compiles to the same undefined reference as
  `thread_idx("x")`.
- The first argument of `gpu_launch` is not validated: a function name or an integer literal are both
  accepted in the kernel position.
- `@[gpu]` is an unknown attribute and is ignored; a function carrying it compiles as an ordinary
  function.
- No GPU target is enabled in this LLVM build. `--build=nvptx` fails with
  `NIR: target error: unable to get target for 'nvptx64-nvidia-cuda'`, and `amdgcn` is in the same
  position, so a kernel could not be produced even if the front end emitted one.
- The MLIR dialect operations and the lowering pass exist, but no front-end path creates the
  operations, so the pass has nothing to lower. No test under `tests/cases` mentions `gpu`, `nvptx`
  or `amdgcn`.

The GPU surface is a declared name set and a prepared lowering, not a working backend. Anything you
write with these builtins today compiles through the checker and stops at the linker.
