# Reflection

Narval can be asked about its own code while it compiles. Two mechanisms do it:

- the Zig-style builtins, written `@name(...)`, which answer questions about a type or an
  expression: `@typeName`, `@kind`, `@hasField`, `@fieldNames`, `@fields`, `@methods`, `@sizeOf`,
  `@TypeOf`;
- the AST descriptor `type.ast(f)`, which describes a `comptime def` statement by statement.

There is no run-time reflection. Every one of these is folded by the checker to a literal before
code is generated, so none of it costs anything at run time - and none of it can be driven by a
value that is only known at run time. This page is the companion to [Comptime](12-Comptime): that
page is about running code while compiling, this one is about looking at types and code while
compiling.

## Asking about a type

`@typeName(T)` returns the name of a type as it is written, `@kind(T)` a word for what kind of type
it is (`class`, `interface`, `enum`, `function`, `array`, `vector`, `map`, `tuple`, or `primitive`),
and `@hasField(T, "name")` a `bool` for whether a class has that field:

```narval
class User {
    public mut name: str;
    public mut age: int;
}

write(@typeName(User));
write(@kind(User));
write(@kind(int));
write(@hasField(User, "age"));
write(@hasField(User, "email"));
comptime for f in @fieldNames(User) {
    write(f);
}
```

```console
$ narval prog.nv
User
class
primitive
true
false
age
name
```

`@fieldNames(T)` gives the field names as an array of strings, and it is the reflection that is
easiest to use: an array of strings can be fed straight to a `comptime for`. The names come back
**sorted by name**, not in declaration order - `User` declares `name` then `age`, and the loop
prints `age` then `name`.

`@fields(T)` and `@methods(T)` are the richer forms: `@fields` returns `{name, type_name, index}`
for each field and `@methods` returns `{name, return_type}` for each method. An element is a struct,
and a struct cannot be turned into a run-time value, so a `comptime for` over them only works while
the loop body stays compile-time. This builds a string and runs:

```narval
class User {
    public mut name: str;
    public mut age: int;
}

comptime def names(): str {
    out = "";
    comptime for f in type.fields(User) {
        out = out + f.name + ",";
    }
    return out;
}
comptime r = names();
write(r);
```

```console
$ narval prog.nv
age,name,
```

but the same loop with `write(f.name)` in the body is refused, because that needs the struct itself
as a run-time value:

```narval
class User {
    public mut name: str;
    public mut age: int;
}

comptime for f in @fields(User) {
    write(f.name);
}
```

```console
$ narval prog.nv
error[CE001]: compile-time evaluation failed
prog.nv:6:19: ERROR: compile-time evaluation failed
 6 |   comptime for f in @fields(User) {
   |                     ^

  = note: comptime value of kind 5 cannot be materialised as a runtime literal
```

When the field data has to reach run time, use `@fieldNames` and read the values off a real
instance. There is no `@methodNames` string-only counterpart for methods (Checked 2026-09-12).

### Sizes and types

`@sizeOf(T)` gives the storage size of a primitive, in bytes, and `@TypeOf(expr)` names the type of a
compile-time value:

```narval
write(@sizeOf(int));
write(@sizeOf(bool));
write(@sizeOf(char));
write(@sizeOf(u16));
write(@TypeOf(42));
write(@TypeOf("hi"));
write(@TypeOf(true));
```

```console
$ narval prog.nv
8
1
1
2
int
str
bool
```

`@sizeOf` knows only primitives: `int`, `float`, `str`, `usize` and `isize` are 8, `bool`, `char`,
`u8` and `i8` are 1, `i16`/`u16` are 2, and `i32`/`u32` are 4. Anything else is refused with
`@sizeOf: unsupported type 'User'` (Checked 2026-09-12).

## `type.<fn>(T)` in a comptime context

The same questions can be asked through the word `type`: `type.name(T)`, `type.kind(T)`,
`type.has_field(T, name)`, `type.fields(T)`, `type.methods(T)`. These are usable inside a comptime
expression - the initialiser of a `comptime` binding, or the body of a `comptime def`:

```narval
class User {
    public mut name: str;
    public mut age: int;
}

comptime k = type.kind(User);
write(k);
comptime n = type.name(User);
write(n);
comptime h = type.has_field(User, "age");
write(h);
```

```console
$ narval prog.nv
class
User
true
```

Outside a comptime context the word `type` is not recognised, so `write(type.kind(User))` in
ordinary code is `Identifier 'type' not found.`; use `@kind(User)` there instead. The one exception
is the AST call `type.ast(f)`, which the checker folds inline when a field is read from it, and which
is the subject of the rest of this page (Checked 2026-09-12).

## The AST of a comptime function

`type.ast(f)` describes a `comptime def`. Its argument is the function's name, written either as the
identifier or as a string, and the result is a structure whose fields can be read one at a time:

```narval
comptime def poly(x: int): int {
    y = x * x + 3;
    return y;
}

write(type.ast(poly).name);
write(type.ast(poly).is_macro);
write(type.ast(poly).return_type);
write(type.ast(poly).statement_count);
comptime for n in type.ast(poly).param_names { write(n); }
comptime for k in type.ast(poly).body_kinds { write(k); }
comptime for op in type.ast(poly).expr_ops { write(op); }
```

```console
$ narval prog.nv
poly
false
int
2
x
assignment
return
=
+
*
```

The descriptor has these fields:

| field | what it holds |
|---|---|
| `name` | the function's name as written, with `!` kept for a macro |
| `return_type` | the result type, as text |
| `is_macro` | `bool`; true for a `comptime def name!(...)` macro |
| `statement_count` | the number of top-level statements in the body |
| `param_names` / `param_types` | arrays of the parameter names and their type names |
| `params` | an array of `{index, name, type_name}` |
| `body_kinds` | an array of statement kinds |
| `lines` | the source line of each top-level statement |
| `expr_ops` | the operators used anywhere in the body |
| `calls` | the functions called anywhere in the body |

The statement kinds are the words `declaration`, `assignment`, `return`, `if`, `while`, `for`,
`forever`, `break`, `continue`, and `call`, so `body_kinds` is what a macro reads to see the shape of
the code it was handed. `expr_ops` holds the operators (`=`, `+`, `*`, `-`, `!`, and so on), and
`calls` holds the names of called functions. Both are deduplicated and in first-seen order. Reading
the lines and the calls of another function:

```narval
def helper(x: int): int { return x + 1; }

comptime def useit(x: int): int {
    z = helper(x);
    return z;
}

comptime for c in type.ast(useit).calls { write(c); }
comptime for l in type.ast(useit).lines { write(l); }
```

```console
$ narval prog.nv
helper
4
5
```

A macro describes itself the same way, with `is_macro` true and the `!` kept in the name:

```narval
comptime def twice!(src: str): str {
    return "(" + src + ")";
}

write(type.ast(twice).name);
write(type.ast(twice).is_macro);
```

```console
$ narval prog.nv
twice!
true
```

Only a `comptime def` can be inspected. An ordinary function is not, and the compiler says so rather
than returning an empty descriptor:

```narval
def plain(x: int): int {
    return x;
}
write(type.ast(plain).name);
```

```console
$ narval prog.nv
error[CE001]: compile-time evaluation failed
prog.nv:4:15: ERROR: compile-time evaluation failed
 4 |   write(type.ast(plain).name);
   |                 ^

  = note: type.ast('plain'): only comptime functions can be inspected (declare it with `comptime def`)
```

Building new functions from a descriptor is not implemented yet; `type.ast` is for inspection only
(Checked 2026-09-12).

## Reading and building JSON

`json_field(text, key, default)` reads one top-level field of a JSON object. Strings come back
unescaped, a number comes back as its raw text (so `int` or `float` converts it), `true` and `false`
come back as `bool`, and a missing or `null` key gives the default:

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

The three-argument form is the one the runtime implements; the two-argument form reaches the backend
with the wrong arity and fails to lower (Checked 2026-09-12).

To go the other way - a class to JSON text and back - the work is done by a derive, not by a
builtin. `@[derive(json)]` generates `to_json(): str` and `@[derive(from_json)]` generates
`from_json(s: str): Self`, both instance methods:

```narval
@[derive(json, from_json)]
class User {
    public mut name: str;
    public mut age: int;
}

u = new User();
u.name = "bob";
u.age = 42;
write(u.to_json());

v = u.from_json("{\"name\": \"zoe\", \"age\": 7}");
write(v.name);
write(v.age);
```

```console
$ narval prog.nv
{"name": "bob", "age": 42}
zoe
7
```

There is also a global named `json`, declared by the checker as a map-shaped object with the methods
`parse`, `parseString`, `stringify` (a map to text) and `dump` (a map to a file) - the `parse` family
on this page's map, in other words. No value is bound to it at run time, so a call to any of them
only warns and produces `0`:

```narval
m = {"a": "1"};
write(json.stringify(m));
```

```console
$ narval prog.nv
0
```

The warning that accompanies it is `no value bound for 'json' here; it is only assigned inside a
nested block. Using 0`. So `parse`, `stringify` and `dump` are names the checker knows but the
runtime does not: JSON is read with `json_field` and written with a `derive(json)` `to_json`, and
there is nothing today that writes a map to a file the way `dump` was meant to (Checked 2026-09-12).

## `any`

`any` is not a source-level type. The runtime has an internal `any` base for the boxed values behind
heterogeneous vectors and maps, but there is no spelling for it in a program, so `write(any(5))` is
an unknown identifier and `x: any = 5;` an unknown type:

```narval
write(any(5));
```

```console
$ narval prog.nv
prog.nv:1:7: ERROR: Identifier 'any' not found.
 1 |   write(any(5));
   |         ^^^
```

This is why the values that come back from `spawn`, `wait` and `recv` are typed as `int` by the
checker until the language has a dynamic type to name them with; see [Concurrency](11-Concurrency)
and [Values and Types](05-Values-and-Types) (Checked 2026-09-12).

## `char`

`char` is one of the primitives, so reflection sees it as one: `@kind(char)` is `primitive` and
`@sizeOf(char)` is `1`. The conversion takes a code point or a one-character string and stores the
value modulo 256; `int` converts back out:

```narval
write(@kind(char));
write(@sizeOf(char));
write(char(65));
write(int(char(65)));
```

```console
$ narval prog.nv
primitive
1
A
65
```

A single-quoted literal is not a `char` and neither is an element of a string, so the conversion is
the supported route in and `int` the route out. [Values and Types](05-Values-and-Types) covers the
conversion in full.

## What reflection does not do yet

- `json.parse`, `json.parseString`, `json.stringify` and `json.dump` compile to a warning and `0`,
  because no value is bound to `json` at run time (Checked 2026-09-12).
- `json_field` must be called with three arguments; the two-argument form fails to lower
  (Checked 2026-09-12).
- `@fields(T)`, `@methods(T)` and `type.fields/methods` cannot be read at run time; only
  `@fieldNames(T)` yields plain strings, and it is sorted by name (Checked 2026-09-12).
- `type.ast` cannot build new code, only describe it, and only a `comptime def` can be described
  (Checked 2026-09-12).
- `any` is not a type (Checked 2026-09-12).

`@compileError("message")` belongs to this same evaluator: it fails the build on purpose with that
message, which is how a macro rejects input it does not accept. See [Comptime](12-Comptime) and
[Macros](13-Macros).
