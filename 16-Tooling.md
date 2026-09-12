# Tooling

## From source to binary

`narval prog.nv` compiles and runs. Behind that, the program goes through narval IR, a series of
lowering passes, LLVM IR for the target, and finally a native binary. Each stage can be stopped
and looked at, which is the point of the flags below.

## --emit-nir

The narval IR exactly as codegen left it, before any lowering had a chance to rewrite it:

```console
$ narval --emit-nir prog.nv
"builtin.module"() ({
  "func.func"() <{function_type = (!narval.value) -> !narval.value, sym_name = "nv_write_bridge", sym_visibility = "private"}> ({
  }) : () -> ()
  "func.func"() <{function_type = (!narval.value, !narval.value) -> !narval.value, sym_name = "nv_mul", sym_visibility = "private"}> ({
  }) : () -> ()
  ...
```

Values are `!narval.value` at this stage — every value is still a boxed runtime value, and the
runtime functions the program needs are declared as empty `func.func` bodies for the linker to
resolve later. This is the view to reach for when a program is **rejected**: the diagnostic points
at a line, and this is what that line became.

## --dump-passes

The IR after every lowering pass, in order, followed by the program's own output:

```console
$ narval --dump-passes prog.nv
...
  llvm.func @file_remove(%arg0: !llvm.ptr) -> !llvm.ptr {
    %0 = llvm.call @nv_file_remove_builtin(%arg0) : (!llvm.ptr) -> !llvm.ptr
    llvm.return %0 : !llvm.ptr
  }
}

42
```

By the end the module is in the LLVM dialect: the boxed values are gone and what is left is
pointers and calls.

## --emit-llvm

The LLVM IR for the target, before the object file is written. With `-b` it also builds:

```console
$ narval --emit-llvm -b prog.nv
; ModuleID = 'prog.nv'
source_filename = "prog.nv"
target datalayout = "e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-i128:128-f80:128-n8:16:32:64-S128"
target triple = "x86_64-unknown-linux-gnu"

@__narval_str_handle = internal constant [7 x i8] c"handle\00"

declare void @nv_drop(ptr) local_unnamed_addr

declare ptr @nv_file_remove_builtin(ptr) local_unnamed_addr
```

The string constants the program uses are emitted here, and the runtime functions appear as
`declare` — the definitions come from the runtime library linked in at the end.

## Compiling without running

```console
narval --build, -b        # compile for the current target, do not run
narval --build=<target>   # compile for another target (ex: --build=xtensa)
narval --object, -c       # compile to .o without linking
narval -L <lib>           # link an extra library (ex: ./libfoo.so)
narval --enabled-targets  # list the LLVM targets in this build
```

`--explain-ownership` also sits in this group, reporting the drop decisions the compiler made; see
[Ownership](05-Ownership).

## Writing and running tests

The suite lives in `tests/cases/`, one self-describing `.nv` file per case. The header of the file
states what the case expects, so the file is its own test:

```narval
# Expected:
# 42

write(6 * 7);
```

```console
$ narval case.nv
42
```

A case that must fail states the error instead:

```console
# Error: CE004

@[optimize(parallelize)]
for i in 0..8 {
    write(i);
}
```

The directives are `# Expected:` (the exact stdout), `# Error:` (a diagnostic code the compiler
must emit), `# Stdin:` (input piped to the program) and `# Module:` (extra files the case needs).
The runner walks the directory and reports each case:

```console
$ bash tests/run.sh build/narval
[PASS] zig_inline_for
[PASS] zig_inline_while

=== 107/107 integration tests passed ===
```

`ctest --test-dir build` runs the same suite plus the IR tests, and is what CI uses.

## Diagnostics

A rejected program is reported with its position and a code:

```console
$ narval top3.nv
/tmp/nv/top3.nv:1:5: ERROR: closures cannot appear at module scope
```

The codes group the kinds of refusal:

- **CE001** — a `@[derive(...)]` name with no generator behind it.
- **CE002** — a tensor shape that does not fit the operation.
- **CE003** — a value that cannot be used where it is used, at run time.
- **CE004** — an `@[optimize(...)]` hint the compiler does not implement, refused instead of
  ignored.
