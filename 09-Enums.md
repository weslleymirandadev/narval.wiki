# Enums

An `enum` declares a name for a set of related integer constants. Each variant is a plain number, so
an enum is a way to name the numbers a program passes around, not a new kind of value.

## Declaring an enum

Variants are listed inside braces, separated by commas (a trailing comma is allowed), and they number
themselves from `0` upwards:

```narval
enum Color {
    RED,
    GREEN,
    BLUE
}

write(Color.RED);
write(Color.GREEN);
write(Color.BLUE);
```

```console
$ narval prog.nv
0
1
2
```

A variant is read through the name of its enum and a dot -- `Color.RED`. The bare name `RED` is not a
value: it is not declared anywhere, so `write(RED);` fails with `Identifier 'RED' not found.`

## Choosing the numbers yourself

`= <integer>` fixes a variant's number, and the automatic count continues from there:

```narval
enum Status {
    OK = 1,
    FAILED = 5,
    UNKNOWN
}

write(Status.OK);
write(Status.FAILED);
write(Status.UNKNOWN);
```

```console
$ narval prog.nv
1
5
6
```

Negative values are allowed, and `UNKNOWN` above is `6` because it follows `FAILED = 5`:

```narval
enum Level {
    LOW = -1,
    HIGH = 10,
    TOP
}

write(Level.LOW);
write(Level.HIGH);
write(Level.TOP);
```

```console
$ narval prog.nv
-1
10
11
```

The value after `=` has to be an integer literal. A variant is a name and a number and nothing else:
there is no way to attach a payload to it, and no string, float or expression is accepted where the
number goes.

## A variant is an integer

Because a variant already *is* an `int` by the time it is read, it takes part in arithmetic and
comparison like any other number, and it prints as one:

```narval
enum Color {
    RED,
    GREEN,
    BLUE
}

write(Color.GREEN + 1);
write(Color.BLUE > Color.RED);
write(Color.RED == 0);
```

```console
$ narval prog.nv
2
true
true
```

Use `Color.RED`, not the bare `RED`, and not `"RED"`: there is nothing in the type system that keeps
an enum value apart from the integer it holds, so `Color.RED == 0` is simply true.

## Matching on an enum

A variant makes a natural `match` arm, since each one is a constant:

```narval
enum Color {
    RED,
    GREEN,
    BLUE
}

c = Color.GREEN;

match c {
    Color.RED => write("red"),
    Color.GREEN => write("green"),
    Color.BLUE => write("blue")
}
```

```console
$ narval prog.nv
green
```

Listing every variant is enough -- an exhaustive match needs no `_` arm. (`_` in a `match` is not a
throwaway pattern but a reference to a variable named `default`; see
[Values and Types](05-Values-and-Types).)

## The enum name itself

The name introduced by `enum` is bound to a small record of the variants, so it can be printed and
passed around like any other value -- it renders as a map:

```narval
enum Color {
    RED,
    GREEN,
    BLUE
}

write(Color);
write(str(Color.RED));
```

```console
$ narval prog.nv
<map object>
0
```

The same name is also registered as a type, so it can be written in an annotation, but a variant does
not unify with it: `def same(c: Color): Color` accepted a `Color` parameter, and yet calling it with
`Color.BLUE` is refused with `expected 'Color', got 'int64'`. An enum-typed parameter is therefore
only useful as documentation -- annotate the parameter `int` when you want to pass variants.

An enum can also be declared inside a function body, where it is local to that function:

```narval
def pick(): int {
    enum Suit {
        HEARTS,
        SPADES
    }
    return Suit.SPADES;
}

write(pick());
```

```console
$ narval prog.nv
1
```

## What is not there yet

Checked 2026-09-12: an enum declared at the top level is compiled once into the module scope, and a
`def` that reads one of its variants does not compile -- the attempt fails NIR verification with
`'narval.get_field' op using value defined outside the region` -- so pass the value into the function
as an argument (or declare the enum inside the function) and there is no integration test under
`tests/cases/` covering `enum` at all.
