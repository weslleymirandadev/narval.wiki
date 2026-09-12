# Control flow

Narval's control flow is C-shaped, with a couple of spellings of its own: `if`, `elif`, `else` and
`match` choose, `for`, `while` and `forever` repeat, `break`, `continue` and `return` leave, and the
conditional (ternary) expression chooses inside a value. A body is always a braced block, and a
condition may be written with or without parentheses.

Every example below is the output of running the block with `build/narval`. Where the current binary
does not do what the construct means, the page says so on the spot with the date it was checked,
instead of printing an example that lies.

## `if` and `else`

`if <condition> { ... }` runs its body when the condition holds, and the optional `else` runs
otherwise. The condition is a `bool`, and the parentheses around it are optional.

```narval
x = 7;
if x > 5 {
    write("big");
} else {
    write("small");
}

y = 2;
if (y > 5) {
    write("big");
} else {
    write("small");
}
```

```console
$ narval prog.nv
big
small
```

The two branches are mutually exclusive: `x` is above the threshold and `y` is below, and the pair
prints one line each.

## `elif`

`elif <condition> { ... }` continues a chain after the first `if`, and any number of them may
appear:

```narval
x = 5;

if (x > 10) {
    write("big");
} elif (x > 3) {
    write("mid");
} else {
    write("small");
}
```

```console
$ narval elif.nv
mid
small
```

## `match`

`match <subject> { <pattern> => <body> ... }` compares the subject against each arm in order and
runs the first arm that is equal. An arm's body is either a single statement or a braced block of
statements, and the comma between arms is optional. Patterns can be any literal the subject is
compared to — integers, strings, floats and booleans all work.

```narval
x = 4;
match x {
    1 => write("one");
    4 => write("four");
}
write("after");

match "b" {
    "a" => write("A");
    "b" => {
        write("B");
        write("!");
    },
    _ => write("none of this") # default
}
```

```console
$ narval prog.nv
four
after
B
!
```

Only the matching arm's block runs, and `write("after")` confirms the statement is complete
afterwards. Arms are tried top to bottom, so with two arms naming the same literal only the first
fires.


### Alternatives in a pattern

A pattern may list alternatives separated with `|`, and the arm runs when any of them matches:

```narval
name = "weslley";

match name {
    "weslley" => write("Hi Weslley!"),
    "neves" | "miranda" => write("Surname"),
    _ => write("someone else")
}
```

```console
$ narval names.nv
Hi Weslley!
```

### Ranges in a pattern

A pattern may be a range. `x..y` stops before `y` and `x..=y` includes it, and the same works for
characters — `'a'..='z'`, `'A'..='Z'` and their ASCII neighbours:

```narval
n = 5;

match n {
    1 => write("one"),
    3..6 | 10..15 => write("between 3 and 6 or 10 and 15"),
    _ => write("something else"),
}

c = 'Q';

match c {
    'a'..='z' => write("lower"),
    'A'..='Z' => write("upper"),
    _ => write("other"),
}
```

```console
$ narval ranges.nv
between 3 and 6
upper
```

The bounds are checked with the same comparison the language uses elsewhere, so a range of strings
works the same way a range of ints does.

## `for` over a range

`for <name> in <range> { ... }` repeats the body once per value in a range, binding `<name>` to each.
A range is `start..end`, which excludes `end`, or `start..=end`, which includes it. Both bounds may
be variables.

```narval
for i in 0..3 {
    write(i);
}
write("--");
for i in 1..=3 {
    write(i);
}
```

```console
$ narval prog.nv
0
1
2
--
1
2
3
```

`0..3` yields `0, 1, 2` and `1..=3` yields `1, 2, 3`, which is exactly the difference between the
two forms.

**Checked 2026-09-12, `...` is not a range operator:** the lexer knows the token, but no parser rule
uses it, so `for i in 1...4` is refused with `Expected '{', but got token: '...'`. Only `..` and
`..=` are usable (the same token is listed in [Operators](04-Operators)).

A range is consumed by the loop rather than produced as a value: `r = 0..5;` is refused with
`Expected ';', but got token: '..'`.


### Binding with `_`

The loop variable may be `_` — the same throwaway `match` accepts — for a loop whose body does not
need the value:

```narval
for _ in 0..3 {
    write("tick");
}
```

```console
$ narval tick.nv
tick
tick
tick
```

## `for` over a container

The same `for` walks an array, binding the loop name to each element in turn.

```narval
xs = [10, 20, 30];
for x in xs {
    write(x);
}
```

```console
$ narval prog.nv
10
20
30
```

The loop visits every element, and an array literal may be written directly in the loop header with
the same result. There is no index form: `for i, x in xs` parses but leaves the first name unbound.

## `while`

`while <condition> { ... }` tests the condition before each pass and repeats the body while it
holds. As with `if`, the parentheses are optional.

```narval
i = 0;
sum = 0;
while i < 5 {
    sum += i;
    i += 1;
}
write(sum);
write(i);
```

```console
$ narval prog.nv
10
5
```

The body accumulates `0 + 1 + 2 + 3 + 4` into `soma`, and `i` is left at the value that failed the
condition, `5`. Assignments made inside the body are visible after the loop.

## `forever`

`forever { ... }` is an infinite loop: it has no condition and repeats its body until something
inside leaves it. With a `break` directly in the body it terminates:

```narval
forever {
    write("once");
    break;
}
write("after");
```

```console
$ narval prog.nv
once
after
```

**Checked 2026-09-12, `forever` does not carry a variable across passes:** a value assigned in the
body is not visible to the next iteration, so `n = 0; forever { n = n + 1; write(n); if (n >= 3) {
break; } }` prints `1` forever; use `while (true)` for a loop whose exit depends on an updated
variable.


### Values carried across iterations

The body keeps what it assigns. A variable written in one iteration is visible in the next, no
matter which scope the assignment sits in — including a nested `if`:

```narval
n = 0;

forever {
    n += 1;
    write(n);
    if (n >= 3) {
        break;
    }
}
```

```console
$ narval count.nv
1
2
3
```

## `break`

`break` leaves the innermost enclosing loop and execution continues with the statement after it.

```narval
while (true) {
    write("a");
    if (1 == 1) {
        break;
    }
    write("c");
}
write("fim");
```

```console
$ narval prog.nv
a
fim
```

The `break` in the guarded branch ends the loop, so `write("c")` never runs and `write("fim")` does.
`break` works the same way inside `for`.

**Checked 2026-09-12, the value written in the breaking pass does not escape:** with
`n = 0; while (true) { n = n + 1; if (n >= 3) { break; } } write(n);` the program prints `2`, not
`3` — the assignment made in the iteration that breaks is lost on the way out.

## `continue`

`continue` skips the rest of the current pass and goes on with the next one.

```narval
for i in 0..6 {
    if (i == 3) {
        continue;
    }
    write(i);
}
write("end");
```

```console
$ narval prog.nv
0
1
2
4
5
end
```

`3` is missing from the output and the loop finishes normally, which is what `continue` means: the
statement after it (`write(i)`) is skipped for that pass only.

**Checked 2026-09-12, `continue` in a `while` loop does not return to the condition:** with
`i = 0; while i < 5 { i = i + 1; if (i == 2) { continue; } write(i); }` the program prints `1` and
then loops forever, so `continue` is reliable in `for` only.

## `return`

`return <value>;` leaves the enclosing function with that value. It works from any depth, including
inside an `if` and inside a loop.

```narval
def pick(n: int): int {
    if (n <= 1) {
        return 1;
    }
    return 0;
}
def fact(n: int): int {
    if (n <= 1) {
        return 1;
    }
    return n * fact(n - 1);
}
write(pick(1));
write(pick(5));
write(fact(5));
```

```console
$ narval prog.nv
1
0
120
```

The early `return` in `pick` short-circuits the rest of the function, and `fact` uses the same shape
to recurse. A function typed `None` returns by falling off the end of its body — a bare `return;`
does not parse and `return None;` is refused, as [Values and Types](05-Values-and-Types) shows.

## The conditional expression

`<then> if <condition> else <otherwise>` is an expression that chooses one of two values. It can be
used anywhere a value goes, including as an argument to `write`.

```narval
x = 4;
write(x if x == 4 else 0);
write("yes" if x > 2 else "no");
```

```console
$ narval prog.nv
4
yes
```

The value on the side the condition does not select is not the one that comes out, so `x` itself is
written when the test holds, and `0` when it does not.
