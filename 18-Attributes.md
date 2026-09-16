# Attributes and derive

## Attribute syntax

An attribute is a bracketed list before the declaration it applies to:

```narval
@[derive(eq, debug, json)]
class User {
    public mut name: str;
    public mut age: int;
}
```

Several attributes can be listed in one pair of brackets, and the attributes the compiler knows
are `derive`, `vectorize`, `no_std` and `optimize`. An unknown attribute name is ignored; an
unknown **derive** is an error (CE001).

## @[derive(...)] — methods generated from the fields

`derive` writes methods for a class from its fields. The generators that exist are `eq`, `ord`,
`hash`, `debug`, `clone`, `json` and `from_json`.

### eq — equality

```narval
@[derive(eq)]
class User {
    public mut name: str;
    public mut age: int;
}

a = new User();
a.name = "bob";
a.age = 42;

b = new User();
b.name = "bob";
b.age = 42;

c = new User();
c.name = "bob";
c.age = 7;

write(a.__eq__(b));
write(a.__eq__(c));
```

```console
$ narval eq.nv
true
false
```

`__eq__` compares field by field, so two instances are equal when all their fields are equal.

### ord — ordering, and hash — a hash value

```narval
@[derive(ord, hash)]
class P {
    public mut x: int;
    public mut y: int;
}

a = new P();
a.x = 1;
a.y = 2;

c = new P();
c.x = 3;
c.y = 0;

write(a.__lt__(c));
write(c.__lt__(a));
write(a.__hash__());
write(c.__hash__());
```

```console
$ narval ord_hash.nv
true
false
33
93
```

`ord` generates the comparison (`__lt__`), and `hash` a hash value derived from the fields — which
is what a map needs. The exact hash is not part of the contract; only that equal values hash the
same.

### debug — a readable rendering

```narval
@[derive(debug)]
class User {
    public mut name: str;
    public mut age: int;
}

a = new User();
a.name = "bob";
a.age = 42;

write(a.__str__());
```

```console
$ narval debug.nv
User { name: "bob", age: 42 }
```

`__str__` is also what `str(value)` and `write` use, so a derived class prints readably wherever a
string is expected.

### clone — an independent copy

```narval
@[derive(clone)]
class User {
    public mut name: str;
    public mut age: int;
}

a = new User();
a.name = "bob";
a.age = 42;

b = a.clone();
b.name = "ana";

write(a.name);
write(b.name);
```

```console
$ narval clone.nv
bob
ana
```

Assignment shares a value (see [Ownership](17-Ownership)); `clone()` is how you ask for a second,
independent one. Writing through the clone leaves the original untouched.

### json — out as text, from_json — in from text

```narval
@[derive(json, from_json)]
class User {
    public mut name: str;
    public mut age: int;
    public mut admin: bool;
}

a = new User();
a.name = "bob";
a.age = 42;
a.admin = true;

write(a.to_json());

b = a.from_json("{\"name\": \"zoe\", \"age\": 7, \"extra\": {\"n\": 1}}");
write(b.name);
write(b.age);
write(b.admin == false);
```

```console
$ narval json.nv
{"name": "bob", "age": 42, "admin": true}
zoe
7
true
```

`to_json()` renders the instance; `from_json(text)` builds one from text. Keys the class does not
have are ignored, and a field the text does not carry keeps its default — which is why `admin`
comes back as `false` above. A field whose type cannot be built from JSON is a compile-time error,
not a silent skip (see the case `derive_from_json_rejects_nested_type`).

## Deriving your own

A `comptime def` named `derive_<name>` is a generator: it receives the class name and its fields,
and returns **source code** for a method, which the compiler then compiles as if you had written
it:

```narval
comptime def derive_csv(cls: str, fields: array): str {
    pieces = "str(self." + fields[0].name + ")";
    i = 1;
    while i < len(fields) {
        pieces = pieces + " + \",\" + str(self." + fields[i].name + ")";
        i = i + 1;
    }
    return "public to_csv(): str { return " + pieces + "; }\n";
}

@[derive(debug, eq, csv)]
class User {
    public mut name: str;
    public mut age: int;
}

a = new User();
a.name = "bob";
a.age = 42;

write(a.to_csv());
```

```console
$ narval csv.nv
bob,42
```

The generator runs while the program is compiled, so the method costs nothing at run time and can
be inspected like any other source. Its return type must be `str` — the code — and referring to a
derive that has no generator is the CE001 error. See [Comptime](12-Comptime) for what else runs at
compile time.

## The other attributes

- `@[vectorize]` on an element-wise loop over a float tensor asks for SIMD; see
  [Tensors and SIMD](14-Tensors).
- `@[no_std]` marks a program that is built without libc and the runtime; see
  [Freestanding](21-Freestanding).
- `@[optimize(tile=..., vectorize)]` passes tiling and vectorization hints to the transform pass.
  `@[optimize(parallelize)]` and `@[optimize(unroll=N)]` are refused with a diagnostic rather than
  accepted and ignored — the compiler does not announce capacity it does not have. Use
  `par_for` to run a loop in parallel (see [Concurrency](11-Concurrency)).
