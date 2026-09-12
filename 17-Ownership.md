# Ownership

## Values are reference counted

Assigning a value to another name shares it, it does not copy it:

```narval
class Box {
    mut n: int;
}

a = new Box();
a.n = 1;

b = a;
b.n = 2;

write(a.n);
```

```console
$ narval alias.nv
2
```

`b` and `a` are two names for the same object, so writing through `b` is visible through `a`.
The runtime counts the references and frees the object when the last one goes away; there is no
garbage collector and nothing to close by hand.

## What a closure sees

A closure captures **by value**: names it reads are snapshotted into cells when the closure is
created, so a mutation of a captured variable does not propagate back out. What *is* shared is
the buffer behind a container — which is why a worker writing into a captured tensor works, and a
captured counter does not. See [Concurrency](11-Concurrency).

## The compiler tells you what it decided

`--explain-ownership` reports every drop decision and the reason it made it:

```console
$ narval --explain-ownership alias.nv
[ownership] func @main.start
[ownership] drop nv_create_map after its last use (4 uses)
[ownership] keep nv_box_str: nv_set_field may keep it (no incref across the call)
[ownership] drop nv_get_field after its last use (1 use)
[ownership] keep nv_write_bridge result: it is a view into another object, not a fresh one
```

The two decisions are "drop" — the value is released at its last use — and "keep", with the reason
it was kept: a call that may hold on to it, a value carried across a branch, or a result that is
a view into another object rather than a fresh one.
