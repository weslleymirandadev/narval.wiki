# Modules and FFI

A Narval program is a set of top-level declarations. A module is another such file, and importing
it makes its top-level names available. The same `from ... import` form also reaches outside the
language, to C libraries and to prototypes taken from a C header. `defer` and inline assembly
round out the chapter.

## Importing a module

The module path is a string, and `import *` brings in everything the module declares. A module
called `libmath.nv`:

```narval
def square(x: int): int {
    return x * x;
}

def cube(x: int): int {
    return x * x * x;
}

answer = 42;
```

and the program that imports it:

```narval
from "libmath.nv" import *;
write(square(6));
write(cube(3));
write(answer);
```

```console
$ narval prog.nv
36
27
42
```

The path is resolved next to the importing file, so `"./lib/libmath.nv"` and
`"../stdlib/macros.nv"` both work. A module is an ordinary program: its top-level statements run
when it is loaded, and every top-level `def`, class, enum and variable is exported — there is no
marking of what is public at module level. (`public` exists, but it qualifies a class member; see
[Classes](07-Classes).)

One restriction surprises at first. A function body cannot read a top-level name: a `def` that
mentions a module-level variable, or even a top-level `comptime` constant, is rejected at NIR
verification with `'narval.call_runtime' op using value defined outside the region`. A module
therefore passes such values in as parameters. Checked 2026-09-12.

## Importing names

A comma-separated list imports a subset:

```narval
from "libmath.nv" import square, answer;
write(square(6));
write(answer);
```

```console
$ narval names.nv
36
42
```

The single word `import` on its own (`import libmath;`, `import libmath as math;`) is not a
statement: the parser expects a string after `from`, and a bare `import` is refused with
`Unexpected token in primary expression: 'import'` (Checked 2026-09-12).

## Aliases are parsed but not wired

The grammar accepts `as` on an imported name, but the alias never reaches the scope, so the name is
reported as missing. An `import ... as` on a module name fails the same way, and the namespace form
`import * as name` is accepted by the parser yet folds to nothing. Checked 2026-09-12.

```narval
from "libmath.nv" import square as sq;
write(sq(6));
```

```console
$ narval alias.nv
/tmp/nv/alias.nv:2:7: ERROR: Identifier 'sq' not found.
```

One alias form *does* work: `as` inside a `from extern` import of a C library (below).

## Writing a module

A module is written exactly like a program. This one, `libmac.nv`, holds a compile-time macro, a
compile-time constant and an ordinary function:

```narval
comptime def sql!(src: str): str {
    return "SQL[" + src + "]";
}

comptime LIMIT = 7;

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
$ narval use_macros.nv
SQL[ SELECT 1 ]
7
42
```

Macros and compile-time constants travel with the import, which is how `stdlib/macros.nv` exports
its `sql!` and `regex!` macros. Macros themselves are the subject of a later page; here the point is
that they are ordinary module contents.

## Built-in modules need no import

The compiler always loads `strings`, `grammar` and `file` from `stdlib/`, so their functions are
called directly (see [Strings and file I/O](19-Standard-Library)). Only the two that are libraries
on purpose — `macros` and `sqlite` — are imported explicitly. A program in a directory holding
nothing else still reaches the built-ins:

```narval
write(join(["a", "b", "c"], "-"));
write(trim("  oi  "));
```

```console
$ narval builtin.nv
a-b-c
oi
```

## A module may import another module

Imports nest: a module that imports a module propagates what it needs, and the top-level program
only names its direct dependency. The path in `user.nv` is resolved next to `user.nv` itself. A
module `dep.nv`:

```narval
def dep_value(): int {
    return 7;
}
```

a module `user.nv` that imports it:

```narval
from "./dep.nv" import *;

def user_value(): int {
    return dep_value() + 1;
}
```

and the program:

```narval
from "./user.nv" import *;
write(user_value());
```

```console
$ narval nested.nv
8
```

## Calling C: the `extern` block

An `extern "LANG:LIB" { ... }` block declares C functions and links the library behind the colon.
`math` becomes `-lm`, `stdlib` becomes `-lc`, and a declared function is called like any other:

```narval
extern "C:math" {
    def sqrt(x: float): float;
    def pow(x: float, y: float): float;
}

write(sqrt(16.0));
write(pow(2.0, 10.0));
```

```console
$ narval ffi.nv
4.000000
1024.000000
```

The declarations carry no body, only the signature, and Narval types map to C ones for the call
(`int`, `float`, `str` as `char *`).

## `from extern` import

The other spelling names the functions instead of opening a block, and it is the one form where
`as` works:

```narval
from extern "C:math" import sqrt as root, pow;
write(root(16.0));
write(pow(2.0, 10.0));
```

```console
$ narval extern_import.nv
4.000000
1024.000000
```

A wildcard `from extern "C:math" import *` is not supported and reports the name as missing
(Checked 2026-09-12).

## Prototypes from a C header: `comptime import_c`

`comptime import_c("header.h", link: "m");` reads the prototypes straight from a C header, so the
signatures are written once, in C. The header `mymath.h`:

```c
int abs(int x);
double pow(double base, double exp);
long strlen(const char *s);
```

```narval
comptime import_c("mymath.h", link: "m");
write(abs(-7));
write(pow(2.0, 10.0));
write(strlen("hello"));
```

```console
$ narval import_c.nv
7
1024.000000
5
```

A `char *` result comes back as a Narval string, which is how a function like `getenv` is usable
directly. The header `envprobe.h`:

```c
char *getenv(const char *name);
```

```narval
comptime import_c("envprobe.h", link: "c");
write(len(getenv("HOME")) > 0);
```

```console
$ narval getenv.nv
true
```

## `defer`

`defer` queues a statement to run when the enclosing block finishes. Written with a block or as a
single statement, the deferred code runs after the rest of that block, not before:

```narval
def work(): None {
    defer { write("cleanup"); }
    write("body");
}

work();
```

```console
$ narval defer.nv
body
cleanup
```

Several `defer`s in one block run in reverse order, last queued first:

```narval
def work(): None {
    defer { write("first"); }
    defer { write("second"); }
    write("body");
}

work();
```

```console
$ narval defer_order.nv
body
second
first
```

The unit is the block, so a `defer` inside an `if` runs at the end of that `if`:

```narval
def work(): None {
    if true {
        defer { write("inner"); }
        write("ifbody");
    }
    write("outer");
}

work();
```

```console
$ narval defer_block.nv
ifbody
inner
outer
```

Two limits follow from the current lowering, which emits the deferred body right after the block
rather than unwinding a scope. A function that contains a `defer` *and* a `return` is rejected at
NIR verification (`'narval.return' op must be the last operation in the parent block`), and a
`defer` inside a `while` body makes the loop repeat the deferred statement without ever ending.
Checked 2026-09-12.

## Inline assembly

`asm` is written with a template string, an `input` block naming variables, and an `output` block
binding a result name to an input variable:

```narval
def work(): None {
    x = 1;
    asm { "nop" } input { reg x; } output { x -> r; }
    write(r);
}

work();
```

```console
$ narval asm.nv
1
```

The statement lowers to LLVM inline assembly. Every input contributes a general register (`r`)
holding the variable's integer value, and an output `x -> r` is the classic in/out pair: the
output register is tied to the input's, which is `"=r,0"` in the constraint string, so the
instruction is expected to modify that register and `r` is bound to it. Operand numbering inside
the template follows the constraint order — `$0` is the first output and the inputs come after it,
so with one output and one input `$0` and `$1` are the same register. Results are boxed back as
integers, the op is marked as having side effects (a template whose result is unused is not dropped
as dead code), and several output bindings ride inside a single struct result.

The template is assembly for the target, so what it does depends on where it runs. On x86-64:

```narval
def double_it(v: int): None {
    asm { "addq $1, $0" } input { reg v; } output { v -> r; }
    write(r);
}

double_it(5);
```

```console
$ narval asm.nv
10
```

`addq $1, $0` adds the input register into the output one, and since the two are tied the value
doubles. Constraints are general registers only for now, and an output has to name a variable that
appears in `input`; the checker rejects anything else (Checked 2026-09-16).

`naked_asm def NAME: asm { return \`...\`; }` declares a function whose whole body is raw assembly,
and the name is used as the entry point of a `@[no_std]` build. Here `_start` exits with status 7:

```narval
@[no_std]
naked_asm def _start: asm {
    return `mov $60, %rax
    mov $7, %rdi
    syscall`;
}
```

```console
$ narval -b start.nv && ./start; echo $?
7
```

The body goes out as a single inline asm with no operands, and because there are no operands every
`$` in it is literal — `mov $60, %rax` is written as-is. The instruction sequence is the function,
so nothing is appended after it: a template that does not end the function itself has to provide
its own `ret`. The name still selects the entry symbol (`_start` is preferred over `main`). A
`@[no_std]` program can also use an ordinary `def _start(): int { return ...; }`, which returns its
value as the exit code (Checked 2026-09-16).
