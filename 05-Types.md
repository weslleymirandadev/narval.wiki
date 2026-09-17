# Types

Every value in Narval has a type, and the type is what decides what the value can do: the literal
keywords are values of their own, the numbers and the text come in widths, a collection literal is
named by its punctuation, a class declares a type of yours, and a tensor carries its shape in the
type.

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
the collections below.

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
for their elements; see Tensors below). `int32` and `float32` are distinct types, and the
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
- `json` reads and writes the interchange format: `parse` (text to value), `parseString` (a string
  literal to value), `stringify` (value to text) and `dump` (value to a file, returning the bytes
  written, `-1` when the file cannot be opened):

```narval
m = {"a": "1"};
write(json.stringify(m));
```

```console
$ narval prog.nv
{"a": "1"}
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

## Collections

A collection literal is written with punctuation, and the punctuation is what names the type. Braces
are an array, brackets are a vector, a braced literal holding `key: value` pairs is a map, and
parentheses are a tuple.

| literal | what it is |
| --- | --- |
| `{10, 20, 30}` | array — a fixed run of values |
| `[1, "two", 3.5]` | vector — a dynamic, growable, heterogeneous sequence |
| `{"a": 7, "b": 9}` | map — keyed lookups |
| `(1, "two", 3.5)` | tuple — a fixed, positionally indexed group |

### The four literal forms

Each one prints as you would write it:

```narval
a = {10, 20, 30};
v = [1, "two", 3.5];
m = {"a": 7, "b": 9};
t = (1, "two", 3.5);

write(a);
write(v);
write(len(a));
write(len(v));
```

```console
$ narval prog.nv
[10, 20, 30]
[1, two, 3.500000]
3
3
```

A vector may mix types — the `1` above, the string and the float live in the same vector — while an
array is a run of one element type, and a tuple is a fixed group indexed by position. What makes a
braced literal a *map* is the `:` between a key and its value; with no colon there is nothing to tell
them apart, so `{}` is the empty **array**:

```narval
e = {};
write(len(e));

m = {"a": 7, "b": 9};
write(m["a"]);
write(m["b"]);
```

```console
$ narval prog.nv
0
7
9
```

### Indexing

Index with an integer, or with a variable that holds one. A negative index counts back from the end:

```narval
a = {10, 20, 30};
i = 2;
write(a[0]);
write(a[i]);
write(a[-1]);

v = [1, "two", 3.5];
write(v[2]);

s = "hello";
write(s[0]);
write(s[4]);
```

```console
$ narval prog.nv
10
30
30
3.500000
h
o
```

A string is indexed by byte and yields a one-character `str`, not a `char` (see
the types above). A key that is not present does not stop the program — see
the note at the end of this page.

### Nested indexing

Indexing chains, so a vector of vectors is reached one bracket at a time, and the depth is whatever
you built:

```narval
rows = [["a", "b"], ["c", "d"]];
write(rows[0][0]);
write(rows[1][1]);

cube = [[["deep"]]];
write(cube[0][0][0]);
```

```console
$ narval prog.nv
a
d
deep
```

Because an index is an ordinary expression, it can also be the body of a function:

```narval
def cell_at(m: vector, r: int, c: int): str {
    return m[r][c];
}

rows = [["a", "b"], ["c", "d"]];
write(cell_at(rows, 1, 0));
```

```console
$ narval prog.nv
c
```

### Assigning to an element

`[i]` on the left of `=` is a store, for arrays, vectors and maps alike:

```narval
a = {1, 2, 3};
a[1] = 5;
write(a);

v = [1, 2, 3];
v[1] = 5;
write(v);

m = {"a": 1, "b": 2};
m["a"] = 9;
write(m["a"]);
```

```console
$ narval prog.nv
[1, 5, 3]
[1, 5, 3]
9
```

### Adding an element

A vector grows with `append`, one element at a time; `push` is the same operation under its older
name:

```narval
v = [1, 2, 3];
v.append(4);
write(v);
write(len(v));

for i in 0..3 {
    v.append(i);
}
write(v);
```

```console
$ narval prog.nv
[1, 2, 3, 4]
4
[1, 2, 3, 4, 0, 1, 2]
```

Appending is what makes a vector the container to reach for inside a loop, since an array's length
belongs to its type.

### Slicing

A bracket with a colon is a slice, written `[start:stop:step]`. Every component is optional. The
slice keeps the elements from `start` up to but not including `stop`, taking every `step`-th one:

```narval
v = [1, 2, 3, 4, 5];
write(v[1:3]);
write(v[:2]);
write(v[2:]);
write(v[:]);
write(v[::2]);
write(v[1:5:2]);
```

```console
$ narval prog.nv
[2, 3]
[1, 2]
[3, 4, 5]
[1, 2, 3, 4, 5]
[1, 3, 5]
[2, 4]
```

An omitted `start` is `0`, an omitted `stop` is the length, and an omitted `step` is `1`, so `v[:]`
is every element. A `stop` past the end is clamped, and a range that runs backwards is simply empty:

```narval
v = [1, 2, 3, 4, 5];
write(v[0:99]);
write(v[3:1]);
write(len(v[3:1]));
```

```console
$ narval prog.nv
[1, 2, 3, 4, 5]
[]
0
```

The result is a **new vector**, not a view: writing through it leaves the source alone.

```narval
v = [10, 20, 30, 40];
s = v[1:3];
write(s);
write(len(s));
s[1] = 999;
write(v);
```

```console
$ narval prog.nv
[20, 30]
2
[10, 20, 30, 40]
```

Slicing composes with indexing, so `v[1:3][0]` is the first element of the slice:

```narval
v = [1, 2, 3, 4, 5];
write(v[1:3][0]);
```

```console
$ narval prog.nv
2
```

Slicing an array works the same way, and a sliced **string** is text again.

```narval
a = {10, 20, 30, 40};
write(a[1:3]);

s = "hello world";
write(s[0:5]);
write(s[6:]);
```

```console
$ narval prog.nv
[20, 30]
hello
world
```

### List comprehension

A bracketed expression whose first element is followed by `for` builds a new vector — a list
comprehension. The element expression comes first, then one or more `for target in source` clauses,
then optional `if` filters:

```narval
src = [1, 2, 3, 4];

doubled = [x * 2 for x in src];
write(doubled);

evens = [x for x in src if x % 2 == 0];
write(evens);
```

```console
$ narval prog.nv
[2, 4, 6, 8]
[2, 4]
```

The element may itself be a conditional, giving the map/filter pair in one bracket:

```narval
src = [1, 2, 3, 4];
capped = [x if x < 3 else 0 for x in src];
write(capped);
```

```console
$ narval prog.nv
[1, 2, 0, 0]
```

The source is read like any other expression, so comprehensions nest over whatever you already have,
and the element can index it:

```narval
rows = [[1, 2], [3, 4], [5, 6]];
heads = [r[0] for r in rows];
write(heads);
```

```console
$ narval prog.nv
[1, 3, 5]
```

A range is a source like any other: `[x for x in 0..5]` unrolls it,

```narval
v = [x for x in 0..5];
write(v);
```

```console
$ narval prog.nv
[0, 1, 2, 3, 4]
```

### `len`

`len` takes any container and reports its size:

```narval
write(len({1, 2, 3}));
write(len([1, 2, 3]));
write(len("hello"));
write(len({"a": 1, "b": 2}));
write(len((1, 2, 3)));
```

```console
$ narval prog.nv
3
3
5
2
3
```

For an array, a vector and a string it is the number of elements; for a map it is the number of
entries and for a tuple the number of positions.

### What to watch out for

**Checked 2026-09-16.** The containers behave, but two edges are worth knowing before you write a
loop or an index.

- **Only a tensor refuses an index it does not have.** `write([1, 2, 3][9])` answers `None`, and
  `{1, 2, 3}[9]` answers `None` as well, where the same index on a tensor raises `IndexError`. A
  write past the end is dropped in silence: `v[9] = 7` leaves the vector as it was.
- **An element assignment is not type-checked.** `v = [1, 2, 3]; v[0] = "x";` is accepted and the
  vector is heterogeneous from then on, so the element type of a vector does not keep a write out.

A **string** and a **map** are both iterable: `for c in "hello"` visits its characters, and
`for k in m` visits its keys.

## A new type with `class`

A class declares a type of your own: its fields first, then the methods that work on them.

```narval
class Point {
    x: int;
    y: int;

    public new(x: int, y: int): None {
        self.x = x;
        self.y = y;
    }

    public norm2(): int {
        return self.x * self.x + self.y * self.y;
    }
}

p = new Point(3, 4);
write(p.norm2());
```

```console
$ narval point.nv
25
```

A field is private to its class until it says `public`, and it can only be assigned after
construction when it says `mut`. `new` is the constructor: a method whose name the compiler reads as
"make an instance". [Classes and methods](07-Classes) goes through methods, visibility and
inheritance, and [Enums](09-Enums) is the other way to introduce a type of your own.

## Tensors

A tensor is a dense N-dimensional array, and both the element type and the shape are part of its
type: `Tensor<float, [2, 3]>` is a 2-by-3 matrix whose elements are double-precision floats. Putting
the shape in the type is what turns a whole class of mistakes into compile-time errors — a literal
of the wrong shape, an index of the wrong arity, two shapes that cannot broadcast, a matrix product
whose inner dimensions disagree. None of those are wrong answers at run time; they are refused
before a binary exists.

### The type

A tensor type is written `Tensor<element, [dims]>`: the element type first, then the shape as a
bracketed list of integer dimension sizes.

```narval
a: Tensor<float, [2, 3]> = Tensor.zeros(2, 3);
write(a.shape);
write(a.ndim);
write(a.nelem);
write(a.dtype);
```

```console
$ narval type.nv
[2, 3]
2
6
float64
```

`shape` is the list of dimensions, `ndim` the rank, `nelem` the total element count, and `dtype`
the name of the storage the tensor actually holds. All four describe the same object: a rank-2
tensor of six 64-bit floats.

The element type is one of the numeric types the language has, and the storage really is that
width — the type is not decoration over a single buffer layout:

```narval
f: Tensor<float32, [2]> = Tensor({1.5, 2.5});
i: Tensor<int32, [2]> = Tensor({1, 2});
j: Tensor<int, [2]> = Tensor({1, 2});
write(f.dtype);
write(i.dtype);
write(j.dtype);
```

```console
$ narval dtypes.nv
float32
int32
int64
```

So the element types a tensor accepts are:

- `float` and `float64` — the same 64-bit float; both report `float64`.
- `float32` — a 32-bit float, stored in four bytes.
- `int` and `int64` — the same 64-bit integer; both report `int64`. This matches the scalar rule
  that `int` is 64-bit, so a tensor of `int` really carries 64 bits and `10000000000` survives.
- `int32` — a 32-bit integer.
- `bool` — the name parses (`Tensor<bool, [3]>` is a well-formed type), but no constructor in the
  language produces a boolean tensor today: an array literal holds numeric literals only, and
  `zeros`/`ones` are float. `int8` and `float16` are not types at all and are rejected as
  `Unknown type`.

A dimension can be written `-1` to leave it dynamic. A `-1` axis accepts whatever that axis turns
out to have, so the same type can describe a row count that is not known when the program is
written:

```narval
a: Tensor<float, [-1, 3]> = Tensor({{1.0, 2.0, 3.0}});
write(a.shape);
b: Tensor<float, [-1, 3]> = Tensor({{1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}});
write(b.shape);
```

```console
$ narval dyn.nv
[1, 3]
[2, 3]
```

The shape is checked where the value meets the type. A literal of the wrong shape is refused — the
compiler prints `Expected type 'Tensor<float64, [2, 3]>', but got 'Tensor<float, [2, 2]>'. Type
error: tensor shape mismatch` — and a literal of the wrong rank is refused with `tensor rank
mismatch`. The concrete dimensions are compared one by one, and a `-1` axis is the one wildcard.

### Constructors

The literal constructor `Tensor({...})` infers the shape from the nesting of the array literal:

```narval
c = Tensor({1.0, 2.0, 3.0});
write(c.shape);
write(c.tolist());
```

```console
$ narval literal.nv
[3]
[1.000000, 2.000000, 3.000000]
```

The nesting runs as deep as the rank: a list of numbers is rank 1, a list of lists is rank 2, and
so on. The literal must be rectangular — every row at a given depth must have the same length — or
the constructor refuses it with `Tensor: invalid array literal (must be numeric, non-ragged)`. A
ragged literal like `Tensor({{1.0, 2.0}, {3.0}})` does not compile.

Numeric literals may also be passed directly, and their count sets the shape. A single value makes
a rank-0 tensor, several values a rank-1 tensor:

```narval
d = Tensor(3);
write(d.shape);
write(d.item());
e = Tensor(1.0, 2.0, 3.0);
write(e.shape);
write(e.tolist());
```

```console
$ narval scalar.nv
[]
3
[3]
[1.000000, 2.000000, 3.000000]
```

The other two constructors take a shape as a list of integer literal arguments. `Tensor.zeros`
fills the buffer with zeros and `Tensor.ones` with ones:

```narval
a = Tensor.zeros(2, 3);
b = Tensor.ones(1, 2);
write(a.shape);
write(b.tolist());
```

```console
$ narval fill.nv
[2, 3]
[[1.000000, 1.000000]]
```

The dimensions of `zeros` and `ones` must be integer literals; an expression or a float there is
rejected with `Tensor dimensions must be integer literals`. Both always build a `float64` tensor.

When a declaration carries an element type, that type chooses the storage of a literal
constructor. The literal's own width (a `1.0` written in floating point, an `1` written as an
integer) does not decide — the annotation does:

```narval
a: Tensor<float32, [3]> = Tensor({1.0, 2.0, 3.0});
write(a.dtype);
b: Tensor<int, [3]> = Tensor({1, 2, 3});
write(b.dtype);
c: Tensor<float, [3]> = Tensor({1, 2, 3});
write(c.dtype);
```

```console
$ narval anno.nv
float32
int64
float64
```

Without an annotation the literal decides: if any element is a float the tensor is `float64`,
otherwise `int64`. Note that the annotation governs storage, not just the label. A float literal in
an `int` tensor is truncated toward zero, so `Tensor<int, [2]> = Tensor({1.5, 2.9})` holds the
integers `1` and `2`.

Those three forms — the nested literal, the numeric-literal list, and `zeros`/`ones` — are the
constructors the language has today. `Tensor.full`, `Tensor.eye`, `Tensor.arange`, `Tensor.rand`,
`Tensor.randn` and `Tensor.from_list` are described in the design notes but do not exist in the
compiler; `Tensor.eye(2)` is reported as `Type 'None' does not have method 'eye'`.

### Element access

An element is read with a single index, which is a **flat** offset into the storage in row-major
order, or with one coordinate per dimension:

```narval
a: Tensor<float, [2, 3]> = Tensor({{1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}});
write(a[4]);
write(a[1, 0]);
b: Tensor<float, [2, 2, 2]> = Tensor({{{1.0, 2.0}, {3.0, 4.0}}, {{5.0, 6.0}, {7.0, 8.0}}});
write(b[1, 0, 1]);
```

```console
$ narval index.nv
5.000000
4.000000
6.000000
```

`a[4]` is flat element 4 of a 2-by-3 tensor: the storage is contiguous, so counting four from the
start lands on row 1, column 1, whose value is `5.0`. `a[1, 0]` is the same element by coordinates
— row 1, column 0 — and its value is `4.0`. A flat index works on a tensor of any rank; it just
walks the whole buffer.

A multi-index gives one coordinate per dimension, in order, with the last coordinate moving
fastest — row-major, the same order the literal was written in. For the rank-3 tensor above,
`b[1, 0, 1]` is offset `1*4 + 0*2 + 1 = 5`, which is `6.0`. The offset is computed from the
tensor's own shape at run time, not from a static shape baked into the access, so the same
expression works for any rank and for a tensor whose shape is dynamic.

The number of coordinates is checked at compile time. A tensor access takes either exactly one
index (flat) or exactly one per dimension; giving two coordinates to a rank-3 tensor, or three to
a rank-2 tensor, is reported as

```narval
a: Tensor<float, [2, 3]> = Tensor({{1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}});
write(a[1, 0, 2]);
```

and the compiler says `Tensor has 2 dimension(s), but 3 index(es) were given.` The count is part of
the type, so it is checked where the type is known and never becomes a wrong element at run time.

Reads respect the tensor's own dtype. An integer tensor returns an integer, not a float that
happens to be whole:

```narval
a: Tensor<int, [2]> = Tensor({5, 7});
write(a[0]);
a[0] = 42;
write(a[0]);
b: Tensor<int, [2, 2]> = Tensor({{1, 2}, {3, 4}});
write(b[1, 0]);
```

```console
$ narval int.nv
5
42
3
```

That last line is a multi-index read on an integer tensor, going through the same dtype-aware path
as the single-index reads: the value is loaded with the width the dtype promises, so a `Tensor<int>`
element comes back as the integer it was stored as.

### Assigning to elements

The same two index forms are targets of assignment, and the store follows the tensor's dtype in the
same way the load does:

```narval
a: Tensor<float, [2, 3]> = Tensor.zeros(2, 3);
a[0] = 1.0;
a[1, 2] = 6.0;
write(a.tolist());
```

```console
$ narval assign.nv
[[1.000000, 0.000000, 0.000000], [0.000000, 0.000000, 6.000000]]
```

`a[0]` is the first flat element and `a[1, 2]` is row 1, column 2, so the first cell and the last
cell are the ones written.

Assigning one tensor to another name shares the value rather than copying it — the language has
ownership and reference counting, and a tensor is a value with a buffer behind it. A write through
one name is therefore visible through the other:

```narval
a: Tensor<float, [2]> = Tensor({1.0, 2.0});
b = a;
b[0] = 9.0;
write(a[0]);
```

```console
$ narval share.nv
9.000000
```

A second, independent buffer is not what plain assignment gives; see [Ownership](17-Ownership) for
the rule and the containers it applies to.

### Arithmetic and broadcasting

The element-wise operators on two tensors are `+` and `*`, and `@` is matrix multiply. The two
element-wise operators work shape by shape with broadcasting, keeping the storage dtype of the
operands:

```narval
a: Tensor<float, [3]> = Tensor({1.0, 2.0, 3.0});
b: Tensor<float, [3]> = Tensor({10.0, 20.0, 30.0});
write((a + b).tolist());
write((a * b).tolist());
```

```console
$ narval elementwise.nv
[11.000000, 22.000000, 33.000000]
[10.000000, 40.000000, 90.000000]
```

Broadcasting is right-aligned and follows the NumPy rules: the shapes are lined up from the right,
a missing leading axis is treated as a size of 1, and an axis of size 1 expands to the other
operand's size. A 1-by-3 shape added to a 2-by-3 shape gives a 2-by-3 result, the single row
expanding:

```narval
a: Tensor<float, [1, 3]> = Tensor.ones(1, 3);
b: Tensor<float, [2, 3]> = Tensor.ones(2, 3);
c = a + b;
write(c.shape);
write(c.tolist());
```

```console
$ narval broadcast.nv
[2, 3]
[[2.000000, 2.000000, 2.000000], [2.000000, 2.000000, 2.000000]]
```

A missing leading axis is a 1, so a rank-1 tensor broadcasts against a rank-2 one as if it were a
single row:

```narval
a: Tensor<float, [2, 3]> = Tensor.ones(2, 3);
b: Tensor<float, [3]> = Tensor({1.0, 2.0, 3.0});
c = a + b;
write(c.tolist());
```

```console
$ narval broadcast_row.nv
[[2.000000, 3.000000, 4.000000], [2.000000, 3.000000, 4.000000]]
```

And two different axes of size 1 can each expand, producing an outer-product-shaped result:

```narval
a: Tensor<float, [2, 1]> = Tensor({{2.0}, {3.0}});
b: Tensor<float, [1, 3]> = Tensor({{10.0, 20.0, 30.0}});
c = a * b;
write(c.shape);
write(c.tolist());
```

```console
$ narval broadcast_outer.nv
[2, 3]
[[20.000000, 40.000000, 60.000000], [30.000000, 60.000000, 90.000000]]
```

The shape of the result is part of the type. When two shapes cannot be broadcast — an axis that
disagrees and neither side has size 1 — the program does not compile:

```narval
d: Tensor<float, [2, 3]> = Tensor.zeros(2, 3);
e: Tensor<float, [2, 4]> = Tensor.zeros(2, 4);
f = d + e;
```

The compiler reports it as `shapes are not broadcastable (size-1 axes expand)`, names both operand
shapes (`Tensor<float64, [2, 3]>` and `Tensor<float64, [2, 4]>`), and tags the diagnostic `CE002`,
`shape mismatch in compile-time tensor operation`. The rule is exactly the runtime rule written
down in the type, so a program that compiles cannot fail a broadcast later.

`@` multiplies two rank-2 tensors whose inner dimensions agree, producing the outer shape:

```narval
a: Tensor<float, [2, 3]> = Tensor({{1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}});
b: Tensor<float, [3, 2]> = Tensor({{1.0, 2.0}, {3.0, 4.0}, {5.0, 6.0}});
c = a @ b;
write(c.shape);
write(c.tolist());
```

```console
$ narval matmul.nv
[2, 2]
[[22.000000, 28.000000], [49.000000, 64.000000]]
```

The inner dimensions must match — a 2-by-3 times a 2-by-3 is refused at compile time with the same
`CE002` and the note `inner dimensions must match` — and `@` is rank-2 only: a rank-3 operand is
refused rather than silently flattened.

The element-wise kernels are correct for `float64` storage only: a `float32` or `int64` tensor's
arithmetic reinterprets the buffer and gives wrong numbers, even though its element access is fine.
That is the subject of the last section. The operators themselves are all there — `+`, `-`, `/` and
`*` each compute what they say on a `float64` tensor:

```narval
a: Tensor<float, [3]> = Tensor({1.0, 2.0, 3.0});
b: Tensor<float, [3]> = Tensor({10.0, 20.0, 30.0});
write((a + b).tolist());
write((b - a).tolist());
write((b / a).tolist());
```

```console
$ narval subdiv.nv
[11.000000, 22.000000, 33.000000]
[9.000000, 18.000000, 27.000000]
[10.000000, 10.000000, 10.000000]
```

### tolist

`tolist()` turns a tensor into a nested list whose nesting follows the shape. Rank 1 is a flat
list, rank 2 a list of rows, and so on; float elements appear with six decimal places and integer
elements as integers:

```narval
a: Tensor<float, [2, 3]> = Tensor({{1.0, 2.0, 3.0}, {4.0, 5.0, 6.0}});
write(a.tolist());
b: Tensor<int, [3]> = Tensor({10, 20, 30});
write(b.tolist());
```

```console
$ narval tolist.nv
[[1.000000, 2.000000, 3.000000], [4.000000, 5.000000, 6.000000]]
[10, 20, 30]
```

The nesting tracks the rank one level at a time, so a rank-3 tensor comes back three deep:

```narval
b: Tensor<float, [2, 2, 2]> = Tensor({{{1.0, 2.0}, {3.0, 4.0}}, {{5.0, 6.0}, {7.0, 8.0}}});
write(b.tolist());
```

```console
$ narval tolist3.nv
[[[1.000000, 2.000000], [3.000000, 4.000000]], [[5.000000, 6.000000], [7.000000, 8.000000]]]
```

`item()` is the scalar counterpart: it returns one element as a plain value. On a rank-0 tensor
that is the single element; on a tensor with more than one element it is the first of them.

### Element-wise loops

A loop over a float tensor that has the element-wise shape is the one loop form the tensor lowering
understands. The shape is: a range loop whose body is a single assignment, `C[i] = <expression>`,
where the target is a tensor element indexed by the loop variable and every operand of the
expression is a tensor element indexed by that same variable, a number literal, or a numeric
conversion of the index (`float(i)`).

When that shape holds and the iterations carry nothing between them, the loop is lowered with the
elements never becoming objects. Each operand's raw buffer is taken once, outside the loop, and the
body becomes an `llvm.load` of an `f64`, the arithmetic on those `f64` SSA values, and an
`llvm.store` of an `f64` — real memory operations the vectorizer can widen, instead of an opaque
runtime call per element:

```narval
a: Tensor<float, [4]> = Tensor.ones(4);
b: Tensor<float, [4]> = Tensor.ones(4);
c: Tensor<float, [4]> = Tensor.zeros(4);
for i in 0..4 { c[i] = a[i] + b[i]; }
write(c.tolist());
```

```console
$ narval loop.nv
[2.000000, 2.000000, 2.000000, 2.000000]
```

The value can come from the induction variable instead of memory, and it is still the same
element-wise work: the counter is a numeric operand like a literal, and the `float(i)` the language
requires is exactly the conversion the raw path would compute anyway.

```narval
a: Tensor<float, [4]> = Tensor.zeros(4);
for i in 0..4 { a[i] = float(i) * 2.0; }
write(a.tolist());
```

```console
$ narval loop_index.nv
[0.000000, 2.000000, 4.000000, 6.000000]
```

The shape is what decides this lowering, not the annotation. Compiling the same element-wise loop
with `@[vectorize]` produces the same code and the same result:

```narval
a: Tensor<float, [4]> = Tensor.ones(4);
b: Tensor<float, [4]> = Tensor.ones(4);
c: Tensor<float, [4]> = Tensor.zeros(4);
@[vectorize]
for i in 0..4 { c[i] = a[i] + b[i]; }
write(c.tolist());
```

```console
$ narval loop_vectorize.nv
[2.000000, 2.000000, 2.000000, 2.000000]
```

The two programs above lower to the identical `scf.for` — the annotation only adds the SIMD marker
the transform pass looks for after the loop, and the element-wise loop over a float tensor is
lowered the same way with or without it. The annotation is therefore never needed for an
element-wise tensor loop to work; it asks for a further widening the backend may or may not apply.

A body that is a single assignment to a float tensor element but has an operand that is not a
tensor element — a plane float variable, say — still compiles and runs, taking the general boxed
lowering rather than the raw one:

```narval
a: Tensor<float, [4]> = Tensor({0.0, 0.0, 0.0, 0.0});
x: float = 1.0;
for i in 0..4 { a[i] = a[i] + x; }
write(a.tolist());
```

```console
$ narval loop_operand.nv
[1.000000, 1.000000, 1.000000, 1.000000]
```

Anything further from the shape does not lower while a tensor is in the program: a loop body with
two statements, a loop that does I/O, or an assignment to an `int32` tensor element is refused with
`Only structured control-flow loops are supported.` followed by `NIR lowering error: NIR phase B
failed`. (Without any tensor in the program, a plain `for` with any body lowers and runs; it is the
presence of a tensor that routes loops through the tensor lowering, which accepts only the shape
above.)

### Limits

What exists today, checked against the compiler on 2026-09-12 and stated plainly:

- `-` and `/` on tensors are not implemented: both lower to the add kernel, so `b - a` and `b / a`
  compute `a + b` (see the example above). Use `+` and `*` only.
- Element-wise arithmetic is correct for `float64` and `int32` storage only. A `float32` or `int64`
  tensor reinterprets the buffer in the kernel and returns wrong numbers — for example two `int64`
  tensors `{10, 20}` and `{3, 4}` add to `[13, 0]` instead of `[13, 24]`. Element access, reads,
  writes and `tolist` on those dtypes are correct; it is the arithmetic kernels that are not.
- There are no scalar/tensor mixed operators. `a * 2.0`, `2.0 * a` and `a + 1.0` compile but produce
  an empty value rather than a result.
- The checker unifies `int` with `float`, so an operation between tensors of different element
  types compiles, but the kernel requires both operands to have the same storage dtype, so the
  result is empty.
- `zeros` and `ones` always build `float64`. An `int` annotation is accepted (an int and a float
  unify) but does not change the storage; a `float32` annotation is refused, since `float32` and
  `float64` do not unify.
- Element indices are not bounds-checked. An out-of-range flat read yields an empty value and
  prints `None`; an out-of-range write is dropped. Neither is diagnosed.
- `t[a:b]` slicing does not exist and depends on a view model that is not there yet. `permute`,
  `squeeze`, `unsqueeze`, `expand`, `contiguous` and `clone` are also absent. `reshape(...)` and
  the `.T` property exist and work on rank-2 tensors.
- There are no reductions (`sum`, `mean`, `max`, `min`, `argmax`), no dtype cast (`to(...)`), and
  no boolean tensors. Each is reported as `does not have method`. The constructors described above
  are the whole set.
