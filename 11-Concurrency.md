# Concurrency

Threads are part of the language, not a library. There is no GC and no global lock, so a value
shared between two threads is shared in the real sense — the rules below are what keeps that
sound.

Every example below puts its closure in a named function and calls that function from the top
level: a closure is a value, and a value cannot be created at module scope.

## spawn and wait

`spawn` runs a closure on another thread and returns a slot id; `wait` joins it.

```narval
def greet(): None {
    id = spawn(| | {
        write("from the other thread");
    });

    wait(id);
}

greet();
```

```console
$ narval spawn.nv
from the other thread
```

## Worker to result

A closure captures by value: what it reads is snapshotted into cells when the closure is created,
and a mutation of a captured variable does not propagate back. What *is* shared is the buffer
behind a container — which is what makes the useful pattern possible, a worker writing into a
tensor it captured:

```narval
def fill(): None {
    a: Tensor<float, [8]> = Tensor.zeros(8);

    body = | | {
        for i in 0..8 {
            a[i] = float(i) * 2.0;
        }
    };

    id = spawn(body);
    wait(id);

    write(a.tolist());
}

fill();
```

```console
$ narval worker.nv
[0.000000, 2.000000, 4.000000, 6.000000, 8.000000, 10.000000, 12.000000, 14.000000]
```

The loop inside the closure is not decoration: it is the shape the tensor path can lower, and a
loop that cannot be lowered that way does not compile inside a closure.

## Channels

`chan()` creates a channel, `send` writes a value into it, and `recv` reads one, blocking until a
value is available.

```narval
def send_one(): None {
    c = chan();

    id = spawn(| | {
        send(c, 42);
    });

    write(recv(c));
    wait(id);
}

send_one();
```

```console
$ narval channel.nv
42
```

## par_for

`par_for(body, total)` runs `body` over `[0, total)` split into chunks, one per worker, calling it
as `(start, end)`. The iterations must be independent: a chunk writes its own range and nothing
else.

```narval
def fill_parallel(): None {
    a: Tensor<float, [8]> = Tensor.zeros(8);

    body = |lo: int, hi: int| {
        for i in lo..hi {
            a[i] = float(i) * 2.0;
        }
    };

    write(par_for(body, 8));
    write(a.tolist());
}

fill_parallel();
```

```console
$ narval par.nv
0
[0.000000, 2.000000, 4.000000, 6.000000, 8.000000, 10.000000, 12.000000, 14.000000]
```

It returns `0`, not the body's last value. The number of workers is the host's CPU count, capped
at 8 and at the free slots of the shared thread table, so a program that already spawns cannot
have its budget taken away. If a thread cannot be created, its chunk runs on the calling thread:
a failed spawn becomes more work, never a silently missing iteration.

## What is not there

`@[optimize(parallelize)]` is not implemented. It is refused with a clear diagnostic rather than
accepted and quietly ignored, and `par_for` above is the supported way to run a loop in parallel
today. `@[optimize(unroll=N)]` is refused for the same reason: the count never reaches LLVM's
unroller, which works from its own cost model.
