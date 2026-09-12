# Tensors

A tensor is a dense N-dimensional array, and both the element type and the shape are part of its
type: `Tensor<float, [2, 3]>` is a 2-by-3 matrix whose elements are double-precision floats. Putting
the shape in the type is what turns a whole class of mistakes into compile-time errors — a literal
of the wrong shape, an index of the wrong arity, two shapes that cannot broadcast, a matrix product
whose inner dimensions disagree. None of those are wrong answers at run time; they are refused
before a binary exists.

## The type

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

## Constructors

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

## Element access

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

## Assigning to elements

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

## Arithmetic and broadcasting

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

Two cautions belong here because they are what the operator table actually does today. First, only
`+` and `*` are implemented for tensors. `-` and `/` are accepted by the checker but both lower to
the same add kernel, so `b - a` and `b / a` currently compute `a + b`:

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
[11.000000, 22.000000, 33.000000]
[11.000000, 22.000000, 33.000000]
```

Second, the element-wise kernels are correct for `float64` and `int32` storage only; a `float32` or
`int64` tensor's arithmetic reinterprets the buffer and gives wrong numbers, even though its
element access is fine. This is the subject of the last section.

## tolist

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

## Element-wise loops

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

## Limits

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
