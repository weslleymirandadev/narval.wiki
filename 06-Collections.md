# Collections

A collection literal is written with punctuation, and the punctuation is what names the type. Braces
are an array, brackets are a vector, a braced literal holding `key: value` pairs is a map, and
parentheses are a tuple.

| literal | what it is |
| --- | --- |
| `{10, 20, 30}` | array — a fixed run of values |
| `[1, "two", 3.5]` | vector — a dynamic, growable, heterogeneous sequence |
| `{"a": 7, "b": 9}` | map — keyed lookups |
| `(1, "two", 3.5)` | tuple — a fixed, positionally indexed group |

## The four literal forms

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

## Indexing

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
[Values and types](05-Values-and-Types)). A key that is not present does not stop the program — see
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

## Slicing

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

Slicing an array works the same way. Slicing a **string** does not: both bounds come back empty.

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
[]
[]
```

## List comprehension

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

One thing is not a source: a range. `for x in 0..5` is not accepted inside a comprehension, because
the parser expects the closing `]` where the `..` appears:

```narval
v = [x for x in 0..5];
write(v);
```

```console
$ narval prog.nv
prog.nv:1:18: ERROR: Expected ']', but got token: '..'.
```

Build the range into a vector first (or iterate a vector literal), and the comprehension is happy.

## `len`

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
0
0
```

For an array, a vector and a string it is the number of elements. For a map and a tuple it is `0`,
however many entries they hold — see below.

## What to watch out for

**Checked 2026-09-12.** Three edges are worth knowing before you write a loop or a lookup.

- **A map reached with an integer key is not found.** `m = {1: "one", 2: "two"}; write(m[1]);`
  prints nothing at all, where `write(m["a"])` on a string-keyed map prints the entry. Key maps with
  the strings you look them up with.
- **`len` of a map reports `0`,** even when the map has entries, so a `for key in m` over a map runs
  zero times. `write(len({"a": 1, "b": 2}))` is `0`.
- **A `for` over an array literal visits every element.** `for x in {10, 20, 30} { write(x); }`
  prints `10`, `20` and `30`, the same three values the literal reaches through `[0]`, `[1]` and
  `[2]`.

Iterating a **string literal** with `for` is worse than any of those and segfaults, so index a string
or iterate a vector of its characters instead.
