# Freestanding

`@[no_std]` marks a program that is built without libc and without the Narval runtime: no `malloc`,
no `printf`, no C startup code. What is left is the kernel, reached through syscalls, and the
language itself. It is the one kind of program that needs an entry point of its own.

## Marking a program, and building it

The attribute goes at the top of the program:

```narval
@[no_std]
def _start(): None {
    write("bye");
    exit(7);
}
```

A freestanding program is not run the way an ordinary one is. An ordinary program is JIT-executed,
with the runtime there to start it; a freestanding one has no runtime to start, so it is **built**
first and then run as a binary:

```console
$ narval -b exit.nv
$ ./exit; echo "exit: $?"
bye
exit: 7
```

`-b` (or `--build`) compiles without running and leaves the binary beside the source, named after
the file: `exit.nv` becomes `./exit`. See [Tooling](20-Tooling) for the rest of the compilation
options.

## The entry point

An ordinary program may consist of top-level statements alone, and its `main` is only a convenience.
With no CRT there is nothing to call anything, so a freestanding program names its entry point
itself. The entry point is `def _start`, and `def main` is accepted as well; `_start` wins if both
are present. The result type is `None` or `int`, and the value returned becomes the exit status:

```narval
@[no_std]
def main(): int {
    write("ok");
    return 0;
}
```

```console
$ narval -b ret.nv
$ ./ret; echo "exit: $?"
ok
exit: 0
```

An entry point that returns `None` exits with status 0 once it falls off the end. Returning an `int`
uses that value instead - `_start(): int` with `return 3;` gives exit status 3 - and `exit(code)`
ends the program early with `code`, without waiting for the end.

A `@[no_std]` program with no entry point is refused: the compiler reports that it needs an entry
point, naming the two forms it accepts, `def _start` and `def main`.

## What a freestanding program may use

Without libc and without the runtime, the features that depend on the object graph the std runtime
maintains are not all there. What a freestanding program does have:

- values: `int`, `float`, `bool`, `char`, `str`, and the arithmetic and comparison operators over
  numbers;
- control flow and functions, including recursion;
- collections: array and vector literals, `push`, indexing, `len`, and `for x in v`;
- conversions: `int(v)`, `float(v)`, `str(v)`, `bool(v)`, `char(v)`;
- `Some`, `Ok`, `Err` and `None`;
- `read()` and `read(prompt)`;
- `write(v)` and `exit(code)`.

```narval
@[no_std]
def _start(): None {
    v = [1, 2, 3];
    v[1] = 9;
    v.push(4);
    write(v);
    write(len(v));
    write(int("42") + 1);
    write(str(7));
    write(float("2.5"));
    write(bool(0));
    write(char(65));
    soma = 0;
    for x in v { soma = soma + x; }
    write(soma);
}
```

```console
$ narval -b conv.nv
$ ./conv
[1, 9, 3, 4]
4
43
7
2.500000
false
A
17
```

The conversions behave as in the std runtime: `str(7)` is `"7"`, `float("2.5")` is `2.5`, and
`char(65)` is `"A"`. `write` renders a vector as `[1, 2, 3]`, a `str` as itself, and a float with
six decimals.

What is not there is what a string builder, a hash table and a closure box would need. String
concatenation is unavailable - `+` combines numbers, and there is no way to build a new string - so
text is written piece by piece with `write`. A class, a map or a closure is refused: the compiler
rejects top-level runtime code with `'top-level runtime code' not available with @[no_std]`, and one
that reaches the linker fails there, because the freestanding runtime has no `nv_create_map` or
`nv_create_closure_c0` to link against.

## Option and Result

`Some`, `Ok` and `Err` build the same tagged values as always, and `write` prints the tag:

```narval
@[no_std]
def _start(): None {
    a = Some(5);
    b = Ok(7);
    c = Err("bad");
    d = None;
    write(a);
    write(b);
    write(c);
    write(d);
}
```

```console
$ narval -b opt.nv
$ ./opt
<object:Option::Some>
<object:Result::Ok>
<object:Result::Err>
<object:Option::None>
```

## Reading input

`read()` reads a line from stdin and gives it back as a `str`; `read(prompt)` writes the prompt
first, with no newline after it:

```narval
@[no_std]
def _start(): None {
    write("in:");
    s = read();
    write(s);
}
```

```console
$ narval -b echo.nv
$ echo world | ./echo
in:
world
```

With a prompt the same program prints `name: bob` for the line `bob`.

## The heap grows past the first arena

Objects live in a bump arena that is never freed. The runtime starts with a 64 KB static arena; when
it fills, the allocator asks the kernel for another chunk with `mmap` (1 MB at a time) and keeps
bumping inside it. The 64 KB is a starting point, not a ceiling. 3000 boxed values and the array
slots that hold them go well past it:

```narval
@[no_std]
def _start(): None {
    a = [];
    i = 0;
    while i < 3000 {
        a.push(i);
        i = i + 1;
    }
    write(len(a));
    write(a[2999]);
}
```

```console
$ narval -b heap.nv
$ ./heap
3000
2999
```

Growing the arena keeps the rule the arena always had: nothing is ever freed, so a longer-lived
program pays for every value it makes. See [Ownership](17-Ownership) for what the std runtime would
have done with the same objects.

## Exiting

The entry point's return value is the exit status, and `exit(code)` ends the program at any point -
the statements after it do not run:

```narval
@[no_std]
def _start(): None {
    write("before");
    exit(2);
    write("after");
}
```

```console
$ narval -b stop.nv
$ ./stop; echo "exit: $?"
before
exit: 2
```

`exit` reaches the kernel directly, so there are no destructors to run and no output buffer to
flush: only what was already written is out. The status is a process exit code, and only its low
eight bits survive, so `exit(-1)` is seen as 255.

The freestanding runtime is a separate, minimal file that provides the same functions the code
generator calls - `write`, the arithmetic, the collections, the conversions - over the arena and raw
syscalls instead of libc. Everything the arena and the syscalls can support behaves as it does
everywhere else in this guide. `@[no_std]` is listed with the other attributes in
[Attributes and derive](18-Attributes).
