# Functions

## A function

A function names its parameters with their types and its result type:

```narval
def twice(x: int): int {
    return x * 2;
}

write(twice(21));
```

```console
$ narval twice.nv
42
```

Arguments are positional and are checked against the parameter types, so calling `twice("a")` is a
type error before anything runs.

## Returning nothing

The result type `None` means the function returns no value, and `return` is then bare (or absent):

```narval
def greet(name: str): None {
    write("hi " + name);
}

greet("bob");
```

```console
$ narval greet.nv
hi bob
```

## Several parameters, and recursion

Parameters are separated by commas, and a function may call itself:

```narval
def add(a: int, b: int): int {
    return a + b;
}

def fact(n: int): int {
    if n < 2 {
        return 1;
    }
    return n * fact(n - 1);
}

write(add(20, 22));
write(fact(5));
```

```console
$ narval more.nv
42
120
```

## Where a function lives

Top-level statements are the program: they run in order, and a function is only code until it is
called. A function named `main` is a convenience — if it exists it is invoked after the top-level
statements — but nothing requires it, and no program needs an entry point unless it is
`@[no_std]` (see [Freestanding](21-Freestanding)).

A named function is not a value: it cannot be assigned or passed. That is what closures are for.

## Closures

A closure is written with `|parameters|: result { body }` and *is* a value — it can be assigned,
passed, and called:

```narval
def twice(x: int): int {
    return x * 2;
}

def run(): None {
    write(twice(21));

    f = |x: int|: int { return x + 1; };
    write(f(41));
}

run();
```

```console
$ narval closures.nv
42
42
```

A closure with no parameters is written `| |` — with the space between the bars, because `||` is
the logical operator:

```narval
def run(): None {
    g = | | { return 7; };
    write(g());
}

run();
```

```console
$ narval noargs.nv
7
```

Two rules shape where a closure can appear:

- **It cannot exist at module scope.** A value cannot be created there, so a closure lives inside a
  function, and that function is called from the top level. The compiler refuses the alternative
  with `closures cannot appear at module scope`.
- **It captures by value.** What the closure reads is snapshotted when it is created, so a mutation
  of a captured variable does not propagate back out. What *is* shared is the buffer behind a
  container, which is what makes a worker writing into a captured tensor work. See
  [Ownership](17-Ownership) and [Concurrency](11-Concurrency).

Because a closure is a value, closures are also how a function gets passed to another function —
the parallel form `par_for(body, total)` takes one (see [Concurrency](11-Concurrency)).

## `mut`

`mut` marks a class field that can be assigned after construction; a field without it is set once
and stays fixed. See [Classes](07-Classes).
