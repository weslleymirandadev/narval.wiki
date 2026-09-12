# Concurrency

Threads are part of the language, not a library. There is no GC and no global lock, so a value
shared between threads is shared in the real sense — the rules below are what keeps that sound.

## What you will learn

- `spawn` and `wait`, and the worker-to-result pattern.
- Channels with `chan`, `send` and `recv`.
- `par_for`, and what its chunking guarantees.
- What the language refuses, and why.


## spawn and wait

`spawn` runs a closure on another thread and returns a slot id; `wait` joins it.

    def main(): None {
        id = spawn(| | {
            write("from the other thread");
        });
        wait(id);
    }

## Worker to result

A closure captures **by value**: the values it reads are snapshotted into cells when the closure
is created, and a mutation of a captured variable does not propagate back. What *is* shared is
the buffer behind a container, so the useful pattern is a worker that writes into a tensor it
captured:

    def main(): None {
        a: Tensor<float, [8]> = Tensor.zeros(8);
        body = | | {
            for i in 0..8 { a[i] = float(i) * 2.0; }
        };
        id = spawn(body);
        wait(id);
        write(a.tolist());
    }

This prints `[0.000000, 2.000000, 4.000000, 6.000000, 8.000000, 10.000000, 12.000000,
14.000000]`. Note the loop inside the closure: it is the shape the tensor path can lower (see
Tensors), and it is required — a loop that cannot be lowered that way will not compile inside a
closure.

## Channels

`chan()` creates a channel, `send` writes a value and `recv` reads one, blocking until a value
is available.

    def main(): None {
        c = chan();
        id = spawn(| | {
            send(c, 42);
        });
        write(recv(c));
        wait(id);
    }

## par_for

`par_for(body, total)` runs `body` over `[0, total)` split into chunks, one per worker, invoking
it as `(start, end)`. The body's iterations must be independent: a chunk writes its own range,
and nothing else.

    def main(): None {
        a: Tensor<float, [8]> = Tensor.zeros(8);
        body = |lo: int, hi: int| {
            for i in lo..hi { a[i] = float(i) * 2.0; }
        };
        write(par_for(body, 8));
        write(a.tolist());
    }

`par_for` returns `0`. The number of workers is the host's CPU count, capped at 8 and at the
free slots of the shared thread table, so a program that already spawns cannot have its budget
taken away. If a thread cannot be created, its chunk runs on the calling thread: a failed spawn
becomes more work, never a silently missing iteration. The chunking lives in the runtime because
how many workers exist and how big a chunk is are facts about the machine, not about the
program.

## What is not there

`@[optimize(parallelize)]` is **not implemented**. It is refused with a clear diagnostic (CE004)
rather than accepted and ignored — the compiler does not announce capacity it does not have.
`par_for` is the supported way to run a loop in parallel today. `@[optimize(unroll=N)]` is
refused for the same reason: the count never reaches LLVM's unroller, which works from its own
cost model.

## Verify it yourself

    def main(): None {
        a: Tensor<float, [8]> = Tensor.zeros(8);
        body = |lo: int, hi: int| {
            for i in lo..hi { a[i] = float(i) * 2.0; }
        };
        write(par_for(body, 8));
        write(a.tolist());
    }

    $ ./build/narval par.nv
    0
    [0.000000, 2.000000, 4.000000, 6.000000, 8.000000, 10.000000, 12.000000, 14.000000]

Every block on this page was run. The chunk count is not asserted anywhere, because it depends
on the host: it is `min(cpu count, 8, free thread slots)`.

## Pitfalls

- A closure captures **by value**: a mutation of a captured variable does not propagate out. What
  is shared is the buffer behind a container — that is why the worker-to-result pattern works and
  a captured counter does not.
- `par_for` runs over `[0, total)`. A loop starting anywhere else needs the index shifted inside
  the closure.
- `par_for` returns `0`, not the body's last value.

## Next

-> [10 Comptime](10-Comptime)
