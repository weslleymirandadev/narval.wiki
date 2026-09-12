# Macros

A macro is a call whose argument is **source text** rather than a value, and which runs at **compile
time**. It is written `name! { ... }` -- a name, a `!`, and a brace block holding the argument. The
parser does not parse that block: it scans forward to the matching `}` (counting nested braces) and
builds a `MacroCallNode` that carries the text between them byte for byte. During checking, before
anything runs, the compiler hands that string to the macro and replaces the call with the value the
macro returns.

## Calling a macro

```narval
from "macros" import *;

write(sql! { SELECT *   FROM   users });
write(regex! { a(b|c)*[0-9] });
write(route! { GET /users/:id });
```

```console
$ narval prog.nv
SELECT * FROM users
a(b|c)*[0-9]
GET /users/:id
```

`from "macros" import *;` pulls in `stdlib/macros.nv`, which defines `sql!`, `regex!` and `route!`.
The block after the `!` is the macro's argument, and it is never parsed as Narval, so it may be a SQL
statement or a regular expression -- text the language itself would not accept. A run of whitespace
inside `sql!` is collapsed to a single space, `regex!` returns the pattern with the surrounding
spaces removed, and `route!` returns the method and path normalised to `"METHOD path"`.

## The argument is verbatim

The text between the braces is captured byte for byte, whitespace included, and that is exactly what
the macro receives. A macro defined in the program itself makes the point:

```narval
comptime def sql!(src: str): str {
    return "query(" + src + ")";
}

write(sql! { SELECT 1 });
q = sql! { SELECT * FROM users };
write(q);
```

```console
$ narval prog.nv
query( SELECT 1 )
query( SELECT * FROM users )
```

The spaces around `SELECT 1` are still part of `src` (it is `" SELECT 1 "`), so the wrapper prints
them as `query( SELECT 1 )`. A macro that wants tidy input has to trim it itself, which is what the
standard-library macros do.

## Defining a macro

A user does define macros. The definition is `comptime def` with a `!` on the name, and one
parameter of type `str` receives the verbatim body:

```narval
comptime def width!(src: str): int {
    return len(src);
}

write(width! { abc });
```

```console
$ narval prog.nv
5
```

The body here is `" abc "` -- the spaces on either side of `abc` are part of the argument -- so
`len` reports `5`. The result of the body replaces the call wherever the call appears, and its type
is whatever the macro declares (here `int`). The body is compilation-time code and uses the comptime
toolkit -- `while`, `if`, indexing, `len()`, string concatenation, `@compileError`, and `@emit` --
not runtime code, so it cannot call ordinary functions or do I/O (see [Comptime](12-Comptime)).

Three things a macro cannot do:

- **It is not a value.** `name!` on its own, with no brace block, is a syntax error, so a macro cannot
  be assigned, passed or stored. The `name! { ... }` call is the only way to reach it.
- **It takes one argument.** The call supplies a single verbatim string; a macro declared with a
  second parameter leaves that parameter unbound and the build fails with `CE003`.
- **Its body cannot call runtime code**, the same restriction that applies to every comptime
  function.

## The standard-library macros

Four macros ship with the compiler.

- `sql! { ... }`, in `stdlib/macros.nv`, requires the statement to start with `SELECT`, `INSERT`,
  `UPDATE`, `DELETE`, `CREATE` or `WITH`, collapses runs of whitespace to single spaces, and returns
  the normalised query.
- `regex! { ... }`, in `stdlib/macros.nv`, checks that `()`, `[]` and `{}` are balanced and returns
  the pattern trimmed.
- `route! { ... }`, in `stdlib/macros.nv`, requires one of `GET`, `POST`, `PUT`, `DELETE` or `PATCH`
  followed by a path beginning with `/`, and returns `"METHOD path"`.
- `grammar! { ... }`, in `stdlib/grammar.nv`, validates a BNF grammar and generates a
  recursive-descent parser for it. `grammar` is one of the built-in modules, so it needs no import
  (see [Modules and FFI](10-Modules-and-FFI)).

## When a macro rejects its input

Validation happens at compile time, so a mistake in the literal stops the build instead of reaching
the runtime. `sql!` rejects a statement that does not begin with a known keyword:

```narval
from "macros" import *;

write(sql! { SELCT x });
```

```console
$ narval prog.nv
prog.nv:123:8: ERROR: compile-time evaluation failed

  = note: @compileError: sql!: expected the query to start with SELECT, INSERT, UPDATE, DELETE, CREATE or WITH
```

and `regex!` rejects an unbalanced group:

```narval
from "macros" import *;

write(regex! { a(b });
```

```console
$ narval prog.nv
prog.nv:157:18: ERROR: compile-time evaluation failed

  = note: @compileError: regex!: unbalanced '('
```

Both are raised by `@compileError`, which aborts evaluation with the message the macro chose; the
generic code `CE001` ("compile-time evaluation failed") is the wrapper. Note that the line and column
name a statement inside the macro's own definition (here in `stdlib/macros.nv`) while the file named
is the program that made the call.

## The grammar macro

`grammar!` reads a BNF grammar and answers with a summary:

```narval
write(grammar! {
    expr   = term (('+' | '-') term)*
    term   = factor (('*' | '/') factor)*
    factor = NUMBER | '(' expr ')'
});
```

```console
$ narval prog.nv
grammar: 3 rule(s) [expr term factor], terminals ['+' '-' '*' '/' NUMBER '(' ')']
```

While it reads, it validates four things: rule names start with a lowercase letter, every
nonterminal used is declared, no rule is directly left-recursive, and no two alternatives of a rule
start with the same symbol (an LL(1) conflict). A violation is a `@compileError`, for example a
left-recursive rule:

```narval
write(grammar! {
    expr = expr '+' term
    term = NUMBER
});
```

```console
$ narval prog.nv
prog.nv:409:39: ERROR: compile-time evaluation failed

  = note: @compileError: grammar!: rule '+rule+' is left recursive
```

(The evaluator renders the message's concatenation as its source placeholders `'+rule+'` rather than
the rule's name.) An LL(1) conflict and a use of an undeclared rule fail the same way:

```narval
write(grammar! { expr = NUMBER | NUMBER });
```

```console
$ narval prog.nv
prog.nv:106:12: ERROR: compile-time evaluation failed

  = note: @compileError: grammar!: rule '+rule+' has two alternatives starting with '+tok+' (not LL(1))
```

```narval
write(grammar! { expr = term | missing });
```

```console
$ narval prog.nv
prog.nv:106:12: ERROR: compile-time evaluation failed

  = note: @compileError: grammar!: rule '+rule+' uses undefined nonterminal '+tok+'
```

## A grammar emits a parser

`grammar!` does more than validate. For every rule it generates a recognizer
`def parse_<rule>(tokens: vector, pos: int): int` and splices those definitions into the program
right after the statement that used the macro, so ordinary code can call them:

```narval
write(grammar! {
    expr   = term (('+' | '-') term)*
    term   = factor (('*' | '/') factor)*
    factor = NUMBER | '(' expr ')'
});
t = ["NUMBER", "+", "NUMBER", "*", "NUMBER"];
write(parse_expr(t, 0) == len(t));
u = ["(", "NUMBER", "+", "NUMBER", ")"];
write(parse_expr(u, 0));
bad = ["NUMBER", "+", "*", "NUMBER"];
write(parse_expr(bad, 0));
```

```console
$ narval prog.nv
grammar: 3 rule(s) [expr term factor], terminals ['+' '-' '*' '/' NUMBER '(' ')']
true
5
1
```

A recognizer walks a vector of token strings and returns the index just after the match, or `-1` when
the rule does not match. A whole input is recognised when `parse_expr(tokens, 0) == len(tokens)`,
which is the `true` on the first line. The second input is one parenthesised expression and consumes
all five tokens, so the index is `5`; the malformed third input matches only its first token, so the
index is `1` and the parse is incomplete.

## SQL at run time

`sql!` validates a statement but does not execute it. The companion module `stdlib/sqlite.nv` defines
a `Sqlite` class that talks to a real database; it is a class rather than a macro, but it is the
other half of the SQL story:

```narval
from "sqlite" import *;

db = new Sqlite();
db.open("/tmp/narval_wiki.db");
db.exec("DROP TABLE IF EXISTS t");
db.exec("CREATE TABLE t (id INTEGER PRIMARY KEY, name TEXT, score REAL)");
db.exec("INSERT INTO t (name, score) VALUES ('bob', 9.5)");
db.exec("INSERT INTO t (name, score) VALUES ('ana', 7)");
n = db.query("SELECT name, score FROM t ORDER BY id");
all = db.rows();
write(n);
write(all[0][0]);
write(all[1][0]);
write(all[1][1]);
write(db.close());
```

```console
$ narval prog.nv
2
bob
ana
7.0
0
```

`query` returns the number of rows and stores them on the handle; `rows()` hands them back as a
vector of vectors, so `all[1][1]` is the second column of the second row (`7.0`).

## Macros in a module

A macro is an ordinary module content, so one defined in a file travels with the import that brings
it in -- which is exactly how `stdlib/macros.nv` exports `sql!`, `regex!` and `route!`. See
[Modules and FFI](10-Modules-and-FFI).
