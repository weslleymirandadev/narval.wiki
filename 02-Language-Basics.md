# Language Basics

Values, control flow, and functions — the smallest set of shapes a program is built from. Every
block on this page was run.

## What you will learn

- How a value is declared and what a type annotation does.
- `if`, `while` and range `for`.
- Functions, closures, and the difference between them.
- The syntax rules that bite.

## Declaring a value

A declaration carries its type; an assignment does not need one, and the compiler can also turn a
first assignment into a declaration:

    n: int = 7;          # declared, with a type
    i = 0;               # a first assignment becomes a declaration

## Control flow

`if` and `while` take a condition and a block. Blocks are braces, and a one-line block still has
them:

    def main(): None {
        n: int = 7;
        if n > 5 { write("big"); } else { write("small"); }
        i = 0;
        while i < 3 { i = i + 1; }
        write(i);
    }

    $ ./build/narval branch.nv
    big
    3

A `for` over a range gives the loop variable each value, end-exclusive:

    for i in 0..3 { write(i); }

    $ ./build/narval ranges.nv
    0
    1
    2

## Functions

A function names its parameter types and its return type:

    def twice(x: int): int { return x * 2; }

A closure is a value: it carries its parameter and return types the same way, and can be assigned,
passed and called like any other value:

    f = |x: int|: int { return x + 1; }

## Verify it yourself

    def twice(x: int): int { return x * 2; }

    def main(): None {
        write(twice(21));
        f = |x: int|: int { return x + 1; };
        write(f(41));
    }

    $ ./build/narval functions.nv
    42
    42

Strings are values too, and `len` counts their bytes:

    $ ./build/narval strings.nv
    narval
    6

## Pitfalls

- Comments start with `#`; `//` is not a comment.
- Keep source ASCII — an en-dash in a comment was enough to break the lexer.
- A closure with no parameters is `| |`, with the space: `||` is not that.
- Closure parameters and return type are written with the same `:` syntax as a function:
  `|x: int|: int { ... }`.
- A closure that captures a variable captures it **by value**; a mutation inside the closure does
  not propagate out. See [05 Ownership](05-Ownership).

## Next

-> [03 Types](03-Types)
