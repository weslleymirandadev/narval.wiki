# Comptime

`comptime` marks code the compiler runs **while it is compiling**, not when the program runs. The
checker evaluates the construct and puts the result into the program as an ordinary literal; by the
time code is generated there is no `comptime` left, and nothing of it survives into the binary. The
work is paid once, at build time, and costs nothing at run time.

## A value fixed while compiling

```narval
comptime N = 1024;
write(N);
```

```console
$ narval comptime_const.nv
1024
```

`N` is not a variable that happens to hold 1024 — it is the constant 1024, inlined at every use.

## Folding arithmetic

The right-hand side can be any constant expression, and it is folded to a single value:

```narval
comptime A = 2 + 3 * 4;
comptime B = (2 + 3) * 4;
comptime F = 1.5 * 4.0;

write(A);
write(B);
write(F);
```

```console
$ narval folding.nv
14
20
6.000000
```

The usual precedence applies (`*` before `+`, parentheses override), `int` is a 64-bit signed
integer and `float` is a double — see [Operators](04-Operators) and
[Values and Types](05-Values-and-Types).

## A comptime expression

A `comptime` expression can also be used where a value is wanted, without naming it:

```narval
x = comptime 2 + 3 * 4;
write(x);
```

```console
$ narval comptime_expr.nv
14
```

The expression is evaluated during checking and the node is replaced by its result.

## A comptime block

A braced block runs all of its statements at compile time:

```narval
comptime {
    V = 5 * 5;
}

write(V);
```

```console
$ narval comptime_block.nv
25
```

Names declared inside the block are visible after it, because the block leaves behind the constants
it computed.

## A comptime function

`comptime def` declares a function that exists for the compiler only:

```narval
comptime def square(n: int): int {
    return n * n;
}

comptime Q = square(12);
write(Q);
```

```console
$ narval square.nv
144
```

A `comptime def` is never compiled to code and is removed from the program — it is *not* callable
from runtime code, where its name does not exist at all. It is a tool for the evaluator.

One comptime function may call another, so a whole computation can be layered:

```narval
comptime def dbl(n: int): int {
    return n + n;
}

comptime def quad(n: int): int {
    return dbl(dbl(n));
}

comptime Q = quad(5);
write(Q);
```

```console
$ narval nested.nv
20
```

## Recursion

Comptime functions may call themselves:

```narval
comptime def fib(n: int): int {
    if n <= 1 { return n; }
    return fib(n - 1) + fib(n - 2);
}

comptime X = fib(10);
write(X);
```

```console
$ narval fib.nv
55
```

Recursion is bounded: beyond 1024 nested calls the compiler stops with a diagnostic instead of
looping forever (see [below](#what-comptime-cannot-do)).

## Comptime inside a function

A `comptime` declaration also works inside a normal function, where it is folded into the function
body:

```narval
def f(): int {
    comptime K = 7;
    return K + 1;
}

write(f());
```

```console
$ narval inside_fn.nv
8
```

## Unrolling a loop

`comptime for` runs the loop in the compiler and emits one copy of the body per iteration:

```narval
comptime for i in 0..3 {
    write(i);
}
```

```console
$ narval unroll.nv
0
1
2
```

No loop, no counter and no comparison are generated — the body appears three times with `i` replaced
by `0`, `1` and `2`. The range may be built from comptime values:

```narval
comptime N = 4;
comptime for i in 0..N {
    write(i);
}
```

```console
$ narval unroll_n.nv
0
1
2
3
```

## A compile-time guard

`comptime if` chooses a branch while compiling and **removes the other one**, so code for a platform
you are not building can be anything at all:

```narval
comptime PLATFORM = "linux";

comptime if PLATFORM == "linux" {
    write("linux-build");
} else {
    write(name_that_does_not_exist);
}
```

```console
$ narval guard.nv
linux-build
```

The `else` branch names an identifier that was never declared, and the program still compiles,
because that branch is dropped before it is checked. This is how target-specific code is written
without the alternative having to be valid.

`else if` cannot follow a `comptime if` — the parser expects `{`. Write the alternatives as nested
`comptime if` statements instead.

## Comptime tables

A `comptime` name may hold a literal array or string, which the compiler treats as constant data:

```narval
comptime T = [1, 2, 3, 4];

write(T[0]);
write(T[3]);

comptime S = "abc";
write(S);
```

```console
$ narval tables.nv
1
4
abc
```

A `comptime for` can walk a table, emitting one statement per element:

```narval
comptime PRIMES = [2, 3, 5, 7, 11, 13];

comptime for p in PRIMES {
    write(p);
}
```

```console
$ narval primes.nv
2
3
5
7
11
13
```

Tables are literal: an array cannot be built up element by element in a comptime function (there is
no array concatenation or `push` in comptime context). See the limits below.

## Comptime parameters

A parameter declared `comptime` must be given a compile-time constant:

```narval
def pow2(comptime N: int): int {
    return N * N;
}

comptime K = 9;

write(pow2(8));
write(pow2(K));
```

```console
$ narval cparam.nv
64
81
```

Passing a runtime value where a `comptime` parameter is expected is refused at the call site.

## Target builtins

`target.arch()` and `target.simd()` are available only in comptime context and report what the
program is being built for:

```narval
comptime ARCH = target.arch();
comptime SIMD = target.simd();

comptime if ARCH == "x86_64" { write("arch-known"); }
comptime if ARCH == "aarch64" { write("arch-known"); }
comptime if ARCH == "riscv64" { write("arch-known"); }

comptime if SIMD == "avx512" { write("simd-known"); }
comptime if SIMD == "avx2" { write("simd-known"); }
comptime if SIMD == "neon" { write("simd-known"); }
comptime if SIMD == "scalar" { write("simd-known"); }
```

```console
$ narval target.nv
arch-known
simd-known
```

Used outside comptime context, `target` is simply not an identifier the checker knows, and the
compiler says so.

## Comptime across imports

Comptime declarations are module members like any other, and `import` brings them in:

```narval
comptime LIMIT = 7;

comptime def sql!(src: str): str {
    return "SQL[" + src + "]";
}

def libval(): int {
    return 42;
}
```

```narval
from "libmac.nv" import *;

write(sql! { SELECT 1 });
write(LIMIT);
write(libval());
```

```console
$ narval imports.nv
SQL[ SELECT 1 ]
7
42
```

A `comptime def` whose name ends in `!` is a macro: the literal text between `{` and `}` is handed to
it as a `str` and the returned source is what the compiler uses. Macros and their call syntax are the
subject of [Macros](13-Macros); here it is enough that the definition and its constant travel through
`import` like everything else.

## `inline`

`inline` is the Zig spelling of the same idea. `inline for` is a compile-time loop, identical to
`comptime for`:

```narval
inline for i in 0..3 {
    write(i);
}
```

```console
$ narval inline_for.nv
0
1
2
```

`inline while` unrolls a loop whose condition the compiler can evaluate, so the counter must itself
be comptime:

```narval
comptime k = 0;

inline while k < 3 {
    write(k);
    k = k + 1;
}
```

```console
$ narval inline_while.nv
0
1
2
```

Only `for` and `while` may follow `inline`; there is no `inline def`, and there is no `comptime
while` — a compile-time loop that is not a `for` is written `inline while`.

## What comptime cannot do

Comptime is deliberately a smaller language than the runtime one. Failures here are reported as
compile-time errors — `CE001` when evaluation itself fails and `CE003` when a runtime value is used
where a compile-time one is required. The first rule is that **a comptime function cannot call a
runtime function** — runtime code may allocate, do I/O and call foreign functions, none of which the
evaluator can perform:

```narval
def runtime_add(a: int, b: int): int {
    return a + b;
}

comptime def bad(n: int): int {
    return runtime_add(n, 1);
}

comptime V = bad(1);
write(V);
```

```console
$ narval prog.nv
prog.nv:6:23: ERROR: compile-time evaluation failed

  = note: 'runtime_add' is not a comptime function (runtime calls are not allowed in comptime context)
```

A runtime value cannot enter a comptime context either, whether as a loop bound or as a `comptime`
argument:

```narval
def run(n: int): None {
    comptime for i in n..3 {
        write(i);
    }
}

run(0);
```

```console
$ narval prog.nv
prog.nv:2:26: ERROR: non-comptime value used in comptime context

  = note: 'n' is not known at compile-time (a runtime value cannot be used in a comptime context)
```

Recursion is capped, and the cap is reported rather than hung on:

```narval
comptime def spin(n: int): int {
    return spin(n + 1);
}

comptime X = spin(0);
write(X);
```

```console
$ narval prog.nv
prog.nv:2:16: ERROR: compile-time evaluation failed

  = note: comptime recursion limit (1024) exceeded in 'spin'
```

And because comptime has no growable containers, a table cannot be assembled in the evaluator:

```narval
comptime def squares(n: int): array {
    out = [];
    i = 0;
    while i < n {
        out = out + [i * i];
        i = i + 1;
    }
    return out;
}

comptime S = squares(4);
write(S[3]);
```

```console
$ narval prog.nv
prog.nv:6:17: ERROR: compile-time evaluation failed

  = note: comptime operator '+' requires numeric operands
```

Three smaller facts are worth knowing before relying on comptime:

- A `comptime def` is invisible to runtime code: calling it from ordinary code gives
  `Identifier 'square' not found.`
- `comptime N = 5; N = 6;` is accepted — the checker does not yet enforce that a comptime binding is
  immutable, so reassigning one silently turns it into an ordinary runtime variable. Treat comptime
  names as constants by convention.
- `@compileError("message")` fails the build deliberately with that message, which is how a macro
  rejects input it does not accept (see [Macros](13-Macros)).

For the type-level reflection builtins (`@typeName`, `@hasField`, `@fieldNames`, `type.ast`), which
are usable from comptime, see [Reflection](16-Reflection). For methods generated from a class's
fields, which is built on comptime, see [Attributes and derive](18-Attributes).
