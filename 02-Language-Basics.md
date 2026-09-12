# Language Basics

## Values

A declaration carries its type. A first assignment can also become a declaration, and then the
type is inferred from the value:

```narval
n: int = 7;          # declared, with a type
i = 0;               # a first assignment becomes a declaration
```

## Control flow

`if` and `while` take a condition and a block. Braces are required, even for a single statement:

```narval
n: int = 7;

if n > 5 {
    write("big");
} else {
    write("small");
}

i = 0;
while i < 3 {
    i = i + 1;
}
write(i);
```

```console
$ narval branch.nv
big
3
```

A `for` over a range hands the loop variable each value, with the end exclusive:

```narval
for k in 0..3 {
    write(k);
}
```

```console
$ narval ranges.nv
0
1
2
```

This is all top-level code: a file is a sequence of statements, and they run in order. None of it
needs to be wrapped in a function.

## Functions

A function names its parameter types and its return type:

```narval
def twice(x: int): int {
    return x * 2;
}
```

## Closures

A closure is a value, and a value cannot be created at module scope — so a closure needs a
function to live in. `def main` is invoked automatically after the top-level statements, which
makes it the natural place:

```narval
def twice(x: int): int {
    return x * 2;
}

def main(): None {
    write(twice(21));

    f = |x: int|: int { return x + 1; };
    write(f(41));
}
```

```console
$ narval functions.nv
42
42
```

A closure is written with the same `:` syntax as a function, and it can be assigned, passed and
called like any other value.

## Strings

```narval
name = "narval";
write(name);
write(len(name));
```

```console
$ narval strings.nv
narval
6
```

## Things to know

- Comments start with `#`; `//` is not a comment.
- A closure with no parameters is `| |`, with the space. `||` is not that.
- A closure captures by value: a mutation of a captured variable does not propagate out. See
  [Ownership](05-Ownership).

Next: [Types](03-Types).
