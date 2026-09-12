# Values and types

## The literal keywords

Narval has four literal keywords: `true`, `false`, `None` and — inside a `match` only — `_`. Each one
is a token of its own rather than an identifier, so none of them can be used as a name.

```narval
write(true);
write(false);
write(true == false);
write(None);
write(str(None));
write(None == None);
```

```console
$ narval prog.nv
true
false
false
<object:Option::None>
None
true
```

`true` and `false` are the two values of the `bool` type. `None` is the value of a type of the same
name, and it is what a function returns when it returns nothing — the AST node for it is
`NoneLiteralNode`. Note how it prints: `write` shows the box behind it, `<object:Option::None>`,
while `str(None)` gives the plain word `None`. `None` is accepted anywhere a value goes (a variable,
an argument to `write`, a comparison):

```narval
x: None = None;
write(x);
d = None;
write(d);
write(d == None);
```

```console
$ narval prog.nv
<object:Option::None>
<object:Option::None>
true
```

One place it is *not* accepted is an explicit `return`. A function typed `None` returns by falling
off the end of its body (see [Functions](03-Functions)): `return;` does not parse, and `return
None;` reaches the backend as a non-void return inside a void function and is refused with

```console
$ narval prog.nv
Found return instr that returns non-void in Function of void return type!
```

so the spelling that works is simply no return at all:

```narval
def work(): None {
    write("working");
}

work();
write("done");
```

```console
$ narval prog.nv
working
done
```

### `_` — the wildcard of a `match`

The `_` in `match` is the `UNDERSCORE` token, and it marks the catch-all arm:

```narval
default = 9;

x = 4;
match x {
    4 => write("four");
    _ => write("other");
}

y = 9;
match y {
    4 => write("four");
    _ => write("other");
}
```

```console
$ narval prog.nv
four
other
```

The parser rewrites `_` into an identifier named `default`, so the arm fires when the value being
matched equals whatever `default` holds — which is why the example binds it. With no `default` in
scope the compiler warns (`no value bound for 'default' here; ... Using 0`), and the subject is
compared against `0` instead, so the arm normally never fires. `_` is not a general-purpose "ignore
this" name for variables or parameters: `_ = 5;` is a parse error (`Unexpected token in primary
expression: '_'`).

### Number and string literals

There is no separate literal node for the keyword-free literals — they all arrive as
`NumericLiteralNode` or `StringLiteralNode` — but the spellings they accept are worth pinning down:

```narval
write(1_000_000);
write(1.5);
write(1e3);
write("double");
write(`backtick`);
write('c');
```

```console
$ narval prog.nv
1000000
1.500000
1000.000000
double
backtick
c
```

Underscores group digits, and `e` marks an exponent. Strings can be written with double quotes or
backticks; single quotes are the one-character form (`'single'` is an error: `Char literal must
contain exactly one character`). Base prefixes, on the other hand, are not implemented: the lexer
reads the leading `0` and stops, so `0x10`, `0b101` and `0o17` are all simply the integer `0`.

## The basic types

The primitive types are `int`, `float`, `bool`, `str`, `char` and `None`. `int` is 64-bit and
`float` is a C double; the width is always part of the type name when it matters (`int8` does not
exist, `int32` and `int64` do). The container types have their own page: see
[Collections](06-Collections).

```narval
i: int = 7;
write(i);
write(2000000000 + 2000000000);

f: float = 2.5;
write(f);
write(1 + 2.5);

b: bool = 3 > 2;
write(b);

s: str = "narval";
write(len(s));
write(s[0]);

c: char = char(65);
write(c);
write(int(c));
```

```console
$ narval prog.nv
7
4000000000
2.500000
3.500000
true
6
n
A
65
```

`int` really is 64-bit rather than a machine word that happens to be wide; the arithmetic never
wraps at 32 bits:

```narval
write(2000000000 + 2000000000);
a = 2147483647;
write(a + 1);
write(1000000 * 1000000);
write(str(-a));
```

```console
$ narval prog.nv
4000000000
2147483648
1000000000000
-2147483647
```

## Widths: `int`/`int64`, `int32`, `float`/`float64`, `float32`

The width-qualified spellings are the same types as their default counterparts when the width is the
default one: `int64` *is* `int`, and `float64` *is* `float` (which is also the name the tensors use
for their elements; see [Tensors](14-Tensors)). `int32` and `float32` are distinct types, and the
distinction is enforced by unification, not by a runtime check — the storage is still a 64-bit box,
so the width is a compile-time discipline:

```narval
a: int64 = int(7);
write(a);
b: int = int64(9);
write(b);
c: float = float64(1.5);
write(c);
d: float64 = float(2.5);
write(d);
```

```console
$ narval prog.nv
7
9
1.500000
2.500000
```

The narrow spellings are not free-form:

```narval
x: int32 = int64(7);
```

```console
$ narval prog.nv
prog.nv:1:17: ERROR: Expected type 'int32', but got 'int64'. Type error: cannot unify 'int64' with 'int32'
```

The same happens in the other direction (`x: int64 = int32(7);` gives *cannot unify 'int32' with
'int64'*), between `int` and `int32` (`x: int = int32(7);`), between `float` and `float32`, and at a
function boundary, where the message names the call instead:

```narval
def takes(n: int): None {
    write(n);
}

takes(int32(7));
```

```console
$ narval prog.nv
prog.nv:5:12: ERROR: Function call argument type error: expected 'int64', got 'int32'
```

`int8` is not a value type at all — it is unknown to the checker:

```narval
x: int8 = 5;
```

```console
$ narval prog.nv
prog.nv:1:1: ERROR: Unknown type: 'int8'
```

The low-level widths (`i8`, `i16`, `u8`, `u32`, `f32`, `ptr`, ...) do exist, but they belong to
`@[abi(...)]` functions and `asm` blocks; there are no literals of those types, so `x: i8 = 5;`
fails to unify.

## What unifies with what

- An integer literal has type `int64`; a float literal has type `float64`. That is why `x: int32 = 7;`
  is an error and `x: int32 = int32(7);` is not.
- `int` and `int64` are interchangeable, as are `float` and `float64`.
- Every other pair of numeric types is a mismatch, and a mismatch is a compile-time error rather than
  a silent conversion. If you want the other width, say so with a conversion.
- Arithmetic mixes `int` and `float` happily (`1 + 2.5` is `3.5`), and integer division is real
  division: `7 / 2` is `3.5`, not `3` (see [Operators](04-Operators)).

Two consequences of those rules are worth spelling out. The first is that the arithmetic operators
themselves are typed at the default width, so a sum of two `int32` values is an `int64` and cannot be
assigned straight to an `int32` variable — wrap the result in the conversion you want:

```narval
s = int32(2) + int32(3);
write(s);

t: int32 = int32(int32(2) + int32(3));
write(t);
```

```console
$ narval prog.nv
5
5
```

The second is that an annotation does not convert anything. Storing a float literal in a variable
annotated `int` is accepted, but the value stays the float it was initialised with:

```narval
h: int = 7.0;
write(h);
```

```console
$ narval prog.nv
7.000000
```

Use `int(7.0)` when you want the value truncated instead.

## Conversions

Conversions are ordinary calls named after the destination type, all of them taking exactly one
argument and all of them usable as expressions:

| call | result | notes |
| --- | --- | --- |
| `int(x)` | `int` (64-bit) | truncates toward zero; parses text |
| `int64(x)` | `int64` | the same type as `int` |
| `int32(x)` | `int32` | same value, narrow type tag |
| `float(x)` | `float` (double) | from numbers or text |
| `float64(x)` | `float64` | the same type as `float` |
| `float32(x)` | `float32` | same value, narrow type tag |
| `bool(x)` | `bool` | truth of a number or text |
| `str(x)` | `str` | the text form of any value |
| `char(x)` | `char` | from a code point or a one-character string |
| `exit(code)` | `None` | stops the process with that status |

### `int`, `int32`, `int64` — toward zero

A float is truncated toward zero, a bool becomes `1` or `0`, and a string is parsed as an integer:

```narval
write(int(3.7));
write(int(-3.7));
write(int("42"));
write(int(true));
write(int32(3.7));
write(int32(-3.7));
```

```console
$ narval prog.nv
3
-3
42
1
3
-3
```

A string that is not an integer is a run-time error, not a zero: `int("3.5")` and `int("abc")` both
stop the program with

```console
$ narval prog.nv
ValueError: invalid literal for int()
```

### `float`, `float32`, `float64`

```narval
write(float(3));
write(float("2.5"));
write(float(true));
write(int64(7));
write(float32(3.5));
```

```console
$ narval prog.nv
3.000000
2.500000
1.000000
7
3.500000
```

`float("abc")` fails the same way, with `ValueError: invalid literal for float()`. Note the
formatting above: `write` renders a float with six decimals. `str` does not — it produces the
shortest text that round-trips, which is also what the two conversions differ on:

```narval
write(3.5);
write(str(3.5));
write(1.0 / 3.0);
write(str(1.0 / 3.0));
```

```console
$ narval prog.nv
3.500000
3.5
0.333333
0.333333333333333
```

### `str` — anyone can describe itself

`str` accepts any value and goes through the type's `__str__` when it has one (see
[Attributes](18-Attributes)), so a class that derives `debug` prints readably wherever a string is
expected. For the primitives:

```narval
write(str(42));
write(str(3.5));
write(str(true));
write(str(None));
write(str('c'));
```

```console
$ narval prog.nv
42
3.5
true
None
c
```

Containers are rendered by their elements, and there the six-decimal rule of `write` shows up
element by element:

```narval
v = [1, "two", 3.5];
write(v);
write(str(v));
m = {"a": 7};
write(m);
```

```console
$ narval prog.nv
[1, two, 3.500000]
[1, two, 3.5]
<map object>
```

`str` of a map is the placeholder `<map object>`; to get JSON text out of a value, see below.

### `bool` — numbers and text

```narval
write(bool(0));
write(bool(5));
write(bool(0.0));
write(bool(0.5));
write(bool(None));
write(bool("true"));
write(bool("false"));
write(bool("0"));
write(bool(""));
```

```console
$ narval prog.nv
false
true
false
true
true
true
false
false
false
```

A number is truthy when it is non-zero. `None` is truthy. A string is parsed: `""`, `"0"` and
`"false"` are false, and any other text — including something as unhelpful as `"no"` — is true.

### `char` — one byte

`char` takes a code point or a one-character string, and the code point is stored modulo 256:

```narval
write(char(65));
write(int(char(65)));
write(char("A"));
write(char(300));
write(int(char(300)));
```

```console
$ narval prog.nv
A
65
A
,
44
```

A single-quoted literal is *not* a `char`, and neither is an element of a string: `c: char = 'a';`
is a type error (`Expected type 'char', but got 'str'`), and indexing a string yields a
one-character `str`, so `int(s[0])` is a run-time `ValueError: invalid literal for int()`. The
supported route into `char` is the conversion itself, and back out with `int`.

### `exit` — stop the process

```narval
write("before");
exit(3);
write("after");
```

```console
$ narval --build prog.nv && ./prog
before
$ echo $?
3
```

`exit` takes the status code as an `int` and returns `None`, so it is only ever used as the last
statement of the path it sits on; nothing after it runs.

## What is not a conversion

Two names that look like conversions are not, and one writes JSON not at all:

- `any(x)` does not exist. There is no dynamic type yet, so the checker types the values that come
  back from `spawn`, `wait` and `recv` as `int` (the runtime has an internal `any` base class, but no
  spelling for it in source). `any(5)` is an unknown identifier, and `x: any = 5;` is an unknown
  type.
- `json` is declared by the checker as a map-shaped global with the methods `parse`, `parseString`,
  `stringify` (a map to text) and `dump` (a map to a file) — but no value is bound to it at run time,
  so a call to any of them compiles with a warning and evaluates to `0`:

```narval
m = {"a": "1"};
write(json.stringify(m));
```

```console
$ narval prog.nv
loc("prog.nv":2:8)warning: no value bound for 'json' here; it is only assigned inside a nested block. Using 0
0
```

What does work on JSON today is the `json_field(text, key[, default])` builtin, which reads one
top-level field of a JSON object as text and falls back to the default (or `""`) when the key is
missing:

```narval
text = "{\"name\": \"bob\", \"age\": 42}";
write(json_field(text, "name", "?"));
write(json_field(text, "age", "?"));
write(json_field(text, "missing", "?"));
```

```console
$ narval prog.nv
bob
42
?
```

Its three-argument form is the one the runtime implements; calling it with two arguments reaches the
backend with the wrong arity and fails to lower.

## A range as a value

A range on the right-hand side of a binding is a container of the values it spans. `mut` gives a
vector, a plain binding gives the array form, and `..` stops before the upper bound while `..=`
includes it:

```narval
mut v = 0..5;
write(v);
write(v[0]);
write(len(v));

c = 0..=5;
write(c);
```

```console
$ narval ranges.nv
[0, 1, 2, 3, 4]
0
5
[0, 1, 2, 3, 4, 5]
```

The range is unrolled while the program is compiled, so nothing of it survives into the binary —
what is left is the container itself, indexable and measurable like any other. Both bounds have to
be integer literals for this form.
