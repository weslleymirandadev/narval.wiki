# Strings and file I/O

A string is a sequence of bytes: it has a length, it can be indexed and compared, and it can be
joined with `+`. On top of that sit two small modules written in Narval itself (`strings` and
`file`) whose functions are compiled into every program, so a program calls them directly:

```narval
write(trim("  hi  "));
write(file_exists("/tmp/narval_probe_9931.txt"));
```

```console
$ narval direct.nv
hi
0
```

There is no import to write. The compiler always loads `strings`, `grammar` and `file` from
`stdlib/`; the `from "..." import` form resolves a file next to the program, which is what the
integration tests arrange when they want an explicit import.

## String literals

A string is written between double quotes. Single quotes make a one-character string (a char
literal), and backticks make a string that may span lines:

```narval
word = "narval";
c = 'x';

block = `first
second`;

write(word);
write(c);
write(len(c));
write(len(block));
write(block);
```

```console
$ narval literals.nv
narval
x
1
12
first
second
```

A double-quoted string cannot contain a raw line break (the lexer rejects it), which is what
backticks are for. The line break inside the backtick string counts as one byte, so `first\nsecond`
is twelve characters.

## Escapes

Inside a literal, a backslash starts an escape. Eight escapes are recognised: `\n` (line feed),
`\t` (tab), `\r` (carriage return), `\0` (NUL), `\\`, `\'`, `\"` and `` \` ``. An escape the
lexer does not know keeps the backslash as it was: `\q` stays the two characters `\` and `q`.

```narval
write("[" + "a\tb" + "]");
write("[" + "quote\"end" + "]");
write("[" + "back\\slash" + "]");
write("[" + "first\nsecond" + "]");
write("[" + "unknown \q escape" + "]");
```

```console
$ narval escapes.nv
[a	b]
[quote"end]
[back\slash]
[first
second]
[unknown \q escape]
```

The `\n` in `"first\nsecond"` is a real line break by the time the string exists, and the
unknown `\q` is passed through untouched.

## Comparison

Strings compare with the usual operators. Equality is byte for byte, and the orderings are
lexicographic on the byte values, which is why `"Z"` sorts before `"a"`:

```narval
write("abc" == "abc");
write("abc" != "abc");
write("abc" < "abd");
write("abc" <= "abc");
write("abd" > "abc");
write("Z" < "a");
write("" < "a");
```

```console
$ narval compare.nv
true
false
true
true
true
true
true
```

## Indexing and length

`len(s)` is the number of bytes and `s[i]` is the one-character string at index `i`, counting
from zero. An index outside the string is not an error; it yields the empty string, and so does a
negative index:

```narval
s = "narval";
write(len(s));
write(s[0]);
write(s[5]);
i = 3;
write(s[i]);
write("[" + s[9] + "]");
write("[" + s[-1] + "]");
write(len(""));
```

```console
$ narval index.nv
6
n
l
v
[]
[]
0
```

## Concatenation

`+` joins two strings. When one side is a string the other side is converted for you, so an int,
a bool, a float or a vector can be appended without calling `str` first:

```narval
write("ab" + "cd");
n = "x";
n = n + "y";
write(n);
write("n=" + 3);
write("b=" + true);
write("f=" + 1.5);
write("v=" + [1, 2]);
```

```console
$ narval concat.nv
abcd
xy
n=3
b=true
f=1.5
v=[1, 2]
```

The float went through the same short form `str` uses, not the six-decimal form `write` uses.

## str() and write

`write(x)` prints the string form of `x` followed by a newline, and `str(x)` returns that string
form without printing it. For a string the two agree; for most other values they agree too. A
float is the exception:

```narval
write(3.5);
write(str(3.5));
write(str(42));
write(str(true));
write(str([1, 2, 3]));
write("len=" + str(len("narval")));
```

```console
$ narval tostring.nv
3.500000
3.5
42
true
[1, 2, 3]
len=6
```

`write` renders a float with six decimals (the C `%f` shape); `str` gives the shortest form that
rounds back to the same double. A vector or array renders as a bracketed list, a map as the
placeholder `<map object>`.

A class that derives `debug` supplies `__str__`, and both `write` and `str` go through it, so an
instance prints as its fields:

```narval
@[derive(debug)]
class User {
    public mut name: str;
    public mut age: int;
}

u = new User();
u.name = "bob";
u.age = 42;

write(u);
write(str(u));
```

```console
$ narval tostring_class.nv
User { name: "bob", age: 42 }
User { name: "bob", age: 42 }
```

## The strings module

This is the whole of `stdlib/strings.nv`. Every function is written in Narval with `while` loops
over indexing and `len`, and the ones that can fail return `-1` or `""` rather than raising,
because the language has no exceptions.

### trim_left

```narval
def trim_left(s: str): str
```

Removes leading spaces only.

```narval
write("[" + trim_left("  hi  ") + "]");
```

```console
$ narval trim_left.nv
[hi  ]
```

### trim_right

```narval
def trim_right(s: str): str
```

Removes trailing spaces only.

```narval
write("[" + trim_right("  hi  ") + "]");
```

```console
$ narval trim_right.nv
[  hi]
```

### trim

```narval
def trim(s: str): str
```

Both ends, by way of `trim_left(trim_right(s))`.

```narval
write("[" + trim("  hi  ") + "]");
write("[" + trim("hi") + "]");
write("[" + trim("   ") + "]");
```

```console
$ narval trim.nv
[hi]
[hi]
[]
```

All three trim functions understand the space character and nothing else: a tab or a newline is a
non-space character to them, so `trim_left("\thi")` is unchanged. Checked 2026-09-12.

### starts_with

```narval
def starts_with(s: str, prefix: str): bool
```

True when `s` begins with `prefix`. An empty prefix is a prefix of everything, and a prefix
longer than `s` is not.

```narval
write(starts_with("hello", "he"));
write(starts_with("hello", "he!"));
write(starts_with("hi", "hello"));
write(starts_with("hello", ""));
```

```console
$ narval starts_with.nv
true
false
false
true
```

### ends_with

```narval
def ends_with(s: str, suffix: str): bool
```

True when `s` ends with `suffix`.

```narval
write(ends_with("hello", "lo"));
write(ends_with("hello", "o!"));
write(ends_with("hello", ""));
```

```console
$ narval ends_with.nv
true
false
true
```

### index_of

```narval
def index_of(s: str, sub: str): int
```

The index of the first occurrence of `sub`, or `-1` when it does not occur. An empty `sub`
reports `0`, and a `sub` longer than `s` reports `-1`.

```narval
write(index_of("hello", "ll"));
write(index_of("hello", "z"));
write(index_of("hello", ""));
write(index_of("hi", "hello"));
```

```console
$ narval index_of.nv
2
-1
0
-1
```

### contains

```narval
def contains(s: str, sub: str): bool
```

`index_of(s, sub) >= 0`, so it follows the same rules: an empty `sub` is contained in everything.

```narval
write(contains("hello", "ell"));
write(contains("hello", "zz"));
write(contains("hello", ""));
```

```console
$ narval contains.nv
true
false
true
```

### substr

```narval
def substr(s: str, start: int, count: int): str
```

`count` characters starting at `start`, clamped to the end of the string. A negative `start`
yields `""`, and so does a zero `count`.

```narval
write("[" + substr("hello", 1, 3) + "]");
write("[" + substr("hello", 3, 99) + "]");
write("[" + substr("hello", 0, 0) + "]");
write("[" + substr("hello", -1, 2) + "]");
```

```console
$ narval substr.nv
[ell]
[lo]
[]
[]
```

### starts_at

```narval
def starts_at(s: str, start: int, sub: str): bool
```

True when `sub` occurs at `start`. It returns false for a negative `start` and for a `sub` that
would run past the end.

```narval
write(starts_at("hello", 1, "ell"));
write(starts_at("hello", 0, "ell"));
write(starts_at("hello", 5, ""));
write(starts_at("hello", 9, "h"));
write(starts_at("hello", -1, "h"));
```

```console
$ narval starts_at.nv
true
false
true
false
false
```

`starts_at(s, i, sub)` is what `index_of`, `split`, `replace` and `count_of` are built from, which
is why it takes the offset as a parameter.

### split

```narval
def split(s: str, sep: str): vector
```

A vector of the pieces between occurrences of `sep`. The separator is not part of the pieces, and
an empty separator returns the whole string as a single part.

```narval
parts = split("a,b,c", ",");
write(len(parts));
write(parts[0]);
write(parts[2]);

gaps = split("a,,b", ",");
write(len(gaps));
write("[" + gaps[1] + "]");

whole = split("abc", "");
write(len(whole));
write(whole[0]);
```

```console
$ narval split.nv
3
a
c
3
[]
1
abc
```

### join

```narval
def join(parts: vector, sep: str): str
```

The inverse of `split`: the elements of `parts` with `sep` between them.

```narval
write(join(["x", "y", "z"], "-"));
write(join(["only"], "-"));
write("[" + join([], "-") + "]");
```

```console
$ narval join.nv
x-y-z
only
[]
```

A vector of one element comes back as itself, and an empty vector as the empty string.

### replace

```narval
def replace(s: str, needle: str, to: str): str
```

Every occurrence of `needle` replaced by `to`. An empty `needle` is ignored and `s` comes back
unchanged.

```narval
write(replace("a-b-c", "-", "+"));
write(replace("hello", "l", "L"));
write(replace("hello", "", "X"));
```

```console
$ narval replace.nv
a+b+c
heLLo
hello
```

### count_of

```narval
def count_of(s: str, sub: str): int
```

The number of non-overlapping occurrences. Matching consumes the occurrence, so `"aaa"` contains
`"aa"` once, not twice. An empty `sub` counts zero.

```narval
write(count_of("banana", "an"));
write(count_of("aaa", "aa"));
write(count_of("hello", ""));
```

```console
$ narval count_of.nv
2
1
0
```

### nv_first_nonspace and nv_last_nonspace

```narval
def nv_first_nonspace(s: str): int
def nv_last_nonspace(s: str): int
```

The two index helpers the trim functions are built from. The first is the index of the first
character that is not a space (or `len(s)` when the string is all spaces); the second is one past
the last non-space character (or `0`).

```narval
write(nv_first_nonspace("  hi"));
write(nv_last_nonspace("hi  "));
write(nv_first_nonspace("   "));
write(nv_last_nonspace("   "));
```

```console
$ narval nonspace.nv
2
2
3
0
```

## The file module

Files go through the `File` class in `stdlib/file.nv`. `open` keeps a handle in a small table
inside the runtime and returns it as an int, `-1` when the file cannot be opened. The modes are
the C ones: `"r"`, `"w"`, `"a"`, and their binary variants.

```narval
class File {
    handle: int;
    public open(path: str, mode: str): int
    public read(): str
    public read_line(): str
    public write(text: str): int
    public close(): int
}
```

`read()` returns the whole remaining content, `read_line()` one line without its newline, and
`write(text)` the number of characters written. `close()` returns `0` on success.

```narval
f = new File();
write(f.open("nota.txt", "w") >= 0);
write(f.write("um\ndois\n"));
write(f.close());

write(file_exists("nota.txt"));

g = new File();
write(g.open("nota.txt", "r") >= 0);
write(g.read_line());
write(g.read_line());
write(g.close());

write(file_remove("nota.txt"));
write(file_exists("nota.txt"));
```

```console
$ narval file_roundtrip.nv
true
8
0
1
true
um
dois
0
0
0
```

The program writes the two-line file, reads it back a line at a time, then removes it; the last
`file_exists` is `0`, so the file is really gone. Note that `write` returns `8`, the byte count of
`"um\ndois\n"`.

Reading the whole content instead of a line at a time uses `read()`:

```narval
f = new File();
f.open("alpha.txt", "w");
f.write("alpha\nbeta");
f.close();

g = new File();
g.open("alpha.txt", "r");
write(g.read());
g.close();

write(file_remove("alpha.txt"));
```

```console
$ narval file_read_all.nv
alpha
beta
0
```

An `open` that fails does not stop the program; it returns a handle below zero, which is easy to
test:

```narval
g = new File();
write(g.open("missing.txt", "r") < 0);
```

```console
$ narval file_open_fail.nv
true
```

### file_exists

```narval
def file_exists(path: str): int
```

`1` when the path exists, `0` when it does not.

```narval
write(file_exists("/tmp/narval_not_here_4471.txt"));

f = new File();
f.open("present.txt", "w");
f.close();
write(file_exists("present.txt"));

write(file_remove("present.txt"));
```

```console
$ narval file_exists.nv
0
1
0
```

### file_remove

```narval
def file_remove(path: str): int
```

Removes a file and returns `0` on success.

```narval
f = new File();
f.open("gone.txt", "w");
f.write("x");
f.close();

write(file_exists("gone.txt"));
write(file_remove("gone.txt"));
write(file_exists("gone.txt"));
```

```console
$ narval file_remove.nv
1
0
0
```

## Reading from the terminal

`read` is the other half of `write`. Called with no argument it reads one line from standard input
and returns it without the trailing newline; called with a string it prints that string first, as
a prompt, and then reads. At end of input it returns the empty string.

```narval
name = read();
write("hi " + name);
```

```console
$ echo bob | narval read_line.nv
hi bob
```

```narval
name = read("Name? ");
write("hi " + name);
```

```console
$ echo bob | narval read_prompt.nv
Name? hi bob
```

The prompt is written without a newline, so the line the user types continues it. It is the same
builtin in both forms: there is no separate `read_prompt` function; the prompt string is simply
the optional argument.
