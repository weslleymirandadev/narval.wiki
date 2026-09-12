# Types

## The basic types

`int` is 64-bit, `float` is double, `bool` is a boolean, `str` is a string.

```narval
big: int = 10000000000;
write(big);

x: float = 1.5;
write(x * 2.0);

flag: bool = 3 > 2;
write(flag);

name: str = "narval";
write(name);
```

```console
$ narval basics.nv
10000000000
3.000000
true
narval
```

## Numeric widths

When the width matters, the type says it: `int8`, `int32`, `int64`, `float32`, `float64`. The
width is part of the type, so `int32` and `int64` do not unify — passing one where the other is
expected is an error, not a silent conversion.

Conversions are written as calls, named after the destination type:

```narval
a: int32 = int32(3.7);
b: float32 = float32(3.5);
write(a);
write(b);
```

```console
$ narval widths.nv
3
3.500000
```

## Tensors carry a dtype

A tensor's element type is one of the numeric types, and the storage really is that width — a
`Tensor<float32, [2]>` holds 32-bit floats, not doubles that pretend to be narrower. See
[Tensors](09-Tensors).
