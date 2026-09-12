# Errors and option values

## `Some`, `Ok`, `Err` and `None`

`Option` models a value that may be absent, and `Result` models a call that may fail. `Some(v)` and
`Ok(v)` wrap a success value, `Err(e)` wraps a failure, and `None` is a literal for the absent case.
All four are ordinary objects, and `write` shows their runtime tag:

```narval
a = Some(5);
b = Ok(7);
c = Err("bad");
d = None;
write(a);
write(b);
write(c);
write(d);
```

```console
$ narval values.nv
<object:Option::Some>
<object:Result::Ok>
<object:Result::Err>
<object:Option::None>
```

The tag is the type name, not the payload: `write(Some(5))` prints `<object:Option::Some>` whatever
the wrapped value is. A value that may be absent is checked with `or` (below), and the type name of
a wrapper is written with the format in [Values and Types](05-Values-and-Types).

## `None` as a value

`None` is a value like any other, so it can be printed, stored, and put in a container:

```narval
write(None);
v = [None, None];
write(v);
```

```console
$ narval none.nv
<object:Option::None>
[<object:Option::None>, <object:Option::None>]
```

It is accepted where the expected type is `None`, and rejected where a concrete type is required:
passing `None` to a parameter of type `int` is a type error, `Function call argument type error:
expected 'int64', got 'None'`. Two shapes are not accepted in this build: reading the result of a
function whose result type is `None` (`x = f();`) fails to lower, and a bare `return None;` inside a
`def f(): None` body fails with `Found return instr that returns non-void in Function of void return
type`. (Checked 2026-09-12)

## `or`: a fallback for an absent value

`expr or fallback` supplies a value to use when `expr` is absent or failed. The fallback is either
an expression or a block whose last statement is its value:

```narval
x = None or 42;
write(x);
y = Some(7) or 42;
write(y);
```

```console
$ narval orval.nv
42
42
```

```narval
x = None or {
    write("fallback");
    99
};
write(x);
```

```console
$ narval orblock.nv
fallback
99
```

The block form runs only when its branch is taken; here it is taken, so `fallback` is printed before
the value `99` is bound to `x`. In this build `or` always yields its right-hand side: `Some(7) or 42`
prints `42`, not the `Some`, even though the intended rule is to keep the left value when it is
`Some` or `Ok`. (Checked 2026-09-12)

## `err`

`err` is a reserved word meant to name the failure inside an `or` handler. The checker binds it and
the parser accepts it, but it never carries the error in this build: writing `x = Err("bad") or {
err };` compiles with the warning `no value bound for 'err' here; it is only assigned inside a
nested block. Using 0`, and `x` is `0`; the value-handler form `x or err` is rejected with `'err'
can only be used inside 'or' expressions`. (Checked 2026-09-12)

## `propagate`

`propagate` is a statement for re-throwing the pending error of a fallible function. It parses and
compiles, but it has no observable effect in this build: it neither re-throws nor returns early.

```narval
def work(): int {
    write("a");
    propagate;
    write("b");
    return 5;
}

write(work());
```

```console
$ narval propagate.nv
a
b
5
```

The statement after `propagate` still runs and the function still returns its value.
(Checked 2026-09-12)

## `try`, `catch`, `finally`, `throw`

`try` runs a block, `catch` handles a thrown error, `finally` runs whatever happened, and `throw`
raises one:

```narval
try {
    write("A");
    throw "boom";
    write("B");
} catch Error e {
    write("C");
} finally {
    write("F");
}
write("D");
```

```console
$ narval trycatch.nv
A
B
C
F
D
```

`catch` may name a type, a variable, both, or neither: `catch { ... }` and `catch Error { ... }` are
both accepted, and match the pending error. Two limits show up in this build. A `throw` inside a
`try` records the error but does not stop the rest of the try body, so `B` still runs and the catch
body runs only after the body completes; `finally` runs after the catch. The bound variable is not
usable: reading it, as in `catch Error e { write(e); }`, crashes the runtime with a segmentation
fault, so the reliable forms are the catch clauses that ignore the variable. An uncaught `throw`
prints the error (`str: boom`) and then crashes. (Checked 2026-09-12)
