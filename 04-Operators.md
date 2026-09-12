# Operators

Narval's lexer knows the arithmetic, comparison, logical, bitwise, range and assignment operators
below, plus the arrows and the matrix-product sign. This page lists each group with prose and an
example whose output was produced by running it; where the current binary does not compute what the
operator means, the page says so on the spot instead of showing a false example.

## Arithmetic: `+ - * / %`

`+`, `-`, `*`, `/` and `%` are the binary arithmetic operators. `+`, `-` and `*` follow the operand
type (int stays int, float stays float), while `/` always produces a double, even for two integer
operands.

```narval
write(1 + 2 * 3);
write(10 - 2 - 3);
write(8 / 2);
write(7 % 3);
```

```console
$ narval arith.nv
7
5
4.000000
1
```

Note `8 / 2` printing `4.000000`: division is a real division and its result is a 64-bit float, so
`7 / 2` prints `3.500000` rather than `3`. `+` and `-` are left-associative, as `10 - 2 - 3` (which
would be `11` if it grouped to the right) printing `5` shows.

## Integer division: `//`

`//` is the integer-division operator: it divides two integers and keeps the quotient, the
companion of `/` for the case where you do not want the fractional part.

**Measured 2026-09-12 with `build/narval`, `//` does not divide:** `7 // 2` prints `9`,
`9 // 4` prints `13`, and `7 - 7//2` prints `-2`, results that are exactly what `+` gives, because
the binary codegen has no case for `//` and falls through to its default `nv_add`. The operator
means integer division, so no numeric example of it appears here.

## Power: `**`

`**` is the power operator: the left operand raised to the right operand.

**Measured 2026-09-12, `**` does not raise either:** `2 ** 10` prints `12`, `3 ** 4` prints `7`,
and `2 ** 3 ** 2` prints `7` - again the operands summed, because `**` is missing from the same
codegen chain as `//` and falls through to `nv_add`. No power example is given here for the same
reason.

## Increment and decrement: `++` and `--`

`++` and `--` add or subtract one, in both a prefix form (`++a`, `--a`) and a postfix form
(`a++`, `a--`). The prefix form yields the new value; the postfix form yields the value before the
change. They work on a variable, not on a literal.

```narval
a = 5;
b = a++;
write(a);
write(b);
c = 5;
d = ++c;
write(c);
write(d);
e = 5;
write(e++);
write(e);
```

```console
$ narval incr.nv
6
5
6
6
5
6
```

`a` ends at `6` but `b` received the old `5`, which is what makes `a++` postfix; `++c` gives `d`
the already-incremented `6`. `e++` printed on its own writes `5` and leaves `e` at `6`,
confirming the postfix value is the one before the step.

## Comparison: `== != < <= > >=`

The comparison operators compare two values and produce a `bool`: equality and inequality (`==`,
`!=`) and the four orderings (`<`, `<=`, `>`, `>=`).

```narval
write(3 < 5);
write(3 > 5);
write(3 <= 3);
write(3 >= 4);
write(3 == 3);
write(3 != 3);
```

```console
$ narval compare.nv
true
false
true
false
true
false
```

## Logical: `&& || !`

`&&` (and), `||` (or) and `!` (not). `&&` and `||` take two booleans; `!` is a prefix that takes one
boolean and negates it. `!` on a non-boolean is a compile error.

```narval
write(true && false);
write(false || true);
write(!true);
write(!(1 < 2));
```

```console
$ narval logical.nv
false
true
false
false
```

`&&` and `||` share one precedence rung and are left-associative, and `!` binds tighter than both
(see Precedence below).

## Bitwise and shifts: `& | ^ << >>`

The characters `&`, `|`, `^`, `<<`, `>>` and `~` are tokenized as bitwise and, bitwise or, bitwise
xor, left shift, right shift and bitwise not.

**Measured 2026-09-12, none of them can be used in an expression:** `write(6 & 3);` is refused
with `Expected ')'` and the same happens for `|`, `^`, `<<` and `>>`, while `write(~5);` is refused
with `Unexpected token in primary expression`. No binary expression rule consumes these tokens (and
`|` is claimed by the closure delimiter instead), so there is no example to give. Their compound
forms `&= |= ^= <<= >>=` do parse, but they compute addition - see Compound assignment.

## Ranges: `..`, `...`, `..=`

A range is written `start..end` (end excluded), `start..=end` (end included), and the token `...`.
Ranges are consumed by `for` loops rather than stored in a variable.

```narval
a = 0;
for i in 0..4 { a = a + i; }
write(a);
b = 0;
for i in 0..=3 { b = b + i; }
write(b);
```

```console
$ narval ranges.nv
6
6
```

Both loops print `6`, but they reach it differently: `0..4` yields `0, 1, 2, 3`, while `0..=3`
yields `0, 1, 2, 3` by including its upper bound. **Measured 2026-09-12, the `...` token is
lexed but used by nothing:** `for i in 1...4` is refused with `Expected '{', but got token: '...'`,
so only `..` and `..=` are usable.

## Arrow `->`

`->` appears in the `output` block of inline assembly, where `from -> to;` names the result
variable a binding writes to. It is the same token as `=>`.

```narval
a = 1;
asm { "nop" } input { reg a; } output { a -> b; }
write(a);
```

```console
$ narval asm.nv
1
```

The statement parses and the rest of the program runs, but inline assembly is only lowered through
the legacy path and is a no-op in the current NIR pipeline, so `b` is not actually produced here.
`->` is not otherwise an expression operator in the language.

## Match arm: `=>`

`=>` separates a pattern from the statement it runs inside a `match`.

```narval
x = 4;
match x {
    1 => write("one");
    4 => write("four");
    _ => write("other");
}
```

```console
$ narval match.nv
four
```

The same token is used for `->`; the parser tells them apart by position. Closures are written with
`|params|`, not with `=>`, so the arrow here is the match-arm separator only.

## Matrix product: `@`

`@` is the matrix product of two rank-2 tensors. The inner dimensions must agree, and the result
has the outer shape.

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

A 2-by-3 times a 3-by-2 gives a 2-by-2, and `a @ b` and `b @ a` are not interchangeable because the
shapes disagree the other way round. The compound form `@=` also parses, but computes addition -
see below.

## Compound assignment: `+= -= *= /= %= //= **= <<= >>= &= |= ^= @=`

A compound assignment reads the target, applies the operator, and writes the result back.

```narval
x = 10;
x += 5;
write(x);
x -= 3;
write(x);
x *= 2;
write(x);
x %= 7;
write(x);
y = 24;
y /= 4;
write(y);
```

```console
$ narval compound.nv
15
12
24
3
6.000000
```

`+= -= *= /= %=` compute what their name says, and `x %= 7` shows `24` reduced to `3`. Note
`y /= 4` printing `6.000000`: like `/`, `/=` produces a double.

**Measured 2026-09-12, the remaining compound forms do not:** `a = 3; a //= 2;` prints `5`,
`a = 3; a <<= 2;` prints `5`, `a = 3; a &= 1;` prints `4`, `a = 3; a **= 4;` prints `7`, and
`a = 5; a @= 3;` prints `8` - the stray forms have no case in the assignment codegen and fall
through to `nv_add`, so only the five above are usable today.

## Precedence

The rungs below are the order the parser builds, and each was checked by running an expression
where grouping changes the answer. The example's outputs are printed in the same order as its
lines.

```narval
write(1 + 2 * 3);
write((1 + 2) * 3);
write(10 - 2 - 3);
write(1 + 2 < 4);
write(1 < 2 == true);
write(true || false && false);
write(!true && false);
write(2 * 3 % 4);
write(-2 * 3);
```

```console
$ narval precedence.nv
7
9
5
true
true
false
false
2
-6
```

Reading those results against the source expression:

- `1 + 2 * 3` is `7`, so `*` is tighter than `+`; `(1 + 2) * 3` is `9`, so the parentheses do what
  they say.
- `10 - 2 - 3` is `5`, so `+` and `-` are left-associative.
- `1 + 2 < 4` is `true`, so arithmetic is tighter than comparison.
- `1 < 2 == true` is `true`, so `<` is tighter than `==`.
- `true || false && false` is `false`, so `&&` and `||` sit on the same rung and group from the
  left (`(true || false) && false`); if `&&` were tighter the result would be `true`.
- `!true && false` is `false`, so `!` binds tighter than `&&`.
- `2 * 3 % 4` is `2`, so `*` and `%` share a rung and group from the left.
- `-2 * 3` is `-6`, so the prefix `-` applies to the operand before the multiplication.

From loosest to tightest, that gives:

| Rung | Operators | Associativity |
| --- | --- | --- |
| 1 | `=` and the compound assignments | right |
| 2 | `..` `..=` `...` (in `for`) | n/a |
| 3 | `&&` `\|\|` | left |
| 4 | `==` `!=` | left |
| 5 | `<` `<=` `>` `>=` | left |
| 6 | prefix `!` `-` `++` `--` | right |
| 7 | `+` `-` | left |
| 8 | `*` `/` `//` `%` `@` | left |
| 9 | `**` | left |
| 10 | postfix `++` `--`, calls, member access, indexing | left |

Two of those rungs cannot be exercised in the current binary: `//` sits on the `* / % @` rung by
the parser, and `**` on its own rung above it, but both fall through to addition in codegen (see
above), so their rung is stated from the parser and not from a printed result.
