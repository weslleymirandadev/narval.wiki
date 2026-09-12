# Collections

## Arrays, vectors and maps

Braces make an array, brackets make a vector, and a key-value pair makes a map:

```narval
a = {1, 2, 3};          # array
v = [1, 2, 3];          # vector
m = {"one": 1, "two": 2};

write(a[0]);
write(v[2]);
write(m["one"]);
```

```console
$ narval collections.nv
1
3
1
```

## Nested indexing and assignment

An element can be indexed and assigned like any other value, and containers nest:

```narval
grid = {{1, 2}, {3, 4}};

write(grid[1][0]);

grid[0][1] = 9;
write(grid[0][1]);
```

```console
$ narval nested.nv
3
9
```

## Length

`len` works on strings and on arrays:

```narval
write(len({1, 2, 3}));
write(len("narval"));
```

```console
$ narval lengths.nv
3
6
```

## Iterating

A `for` walks a container with `for x in container`.

## Strings

Strings compare and index like containers:

```narval
write("abc" == "abc");
write("narval"[0]);
```

```console
$ narval strings.nv
true
n
```

The standard library adds the string functions you would expect on top of this: `trim`,
`starts_with`, `ends_with`, `index_of`, `contains`, `substr`, `split`, `join`, `replace` and
`count_of`, in the `strings` module.

## Notes on what works today

Three things found while writing these examples, all checked on 2026-09-12:

- Iterating an array *literal* stops one element early: `for x in {10, 20, 30}` visits 10 and 20,
  while indexing the same literal reaches all three.
- A map indexed with an integer key returns nothing, silently. String keys work and are what the
  examples above use.
- `len` on a map reports 0.
