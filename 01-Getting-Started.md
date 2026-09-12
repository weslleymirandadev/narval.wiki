# Getting Started

A first program, the command line, and how to tell the compiler what you expect.

## What you will learn

- How to build the compiler and run a program.
- The command-line flags you will actually use.
- Where the tests live and how a test declares its expectation.

## A first program

    def main(): None {
        write("hello");
    }

    $ ./build/narval hello.nv
    hello

Top-level statements run in order, and `def main` is invoked after them — so a program can set
things up at module scope and still have a `main`.

## The command line

    narval                    # open the REPL
    narval prog.nv            # compile and run
    narval --repl, -i, -r     # interactive
    narval --notebook, -n     # notebook
    narval --build, -b        # compile for the current target, do not run
    narval --build=<target>   # compile for another target (ex: --build=xtensa)
    narval --object, -c       # compile to .o without linking
    narval -L <lib>           # link an extra library (ex: ./libfoo.so)
    narval --enabled-targets  # list the LLVM targets in this build

Targets available in this build: aarch64, amdgcn, arm, avr, bpf, bpfeb, bpfel, hexagon,
loongarch64, mips, mips64, mipsel, msp430, native, nvptx, powerpc, powerpc64, riscv32, riscv64,
s390x, sparc, sparcv9, wasm32, wasm64, x86, x86-64, xtensa.

## Looking inside the compiler

    narval --emit-nir prog.nv           # the narval IR as codegen left it
    narval --emit-llvm -b prog.nv       # the LLVM IR after the middle-end
    narval --dump-passes prog.nv        # the IR after every lowering pass
    narval --explain-ownership prog.nv  # every drop decision, and why one was skipped

These are what to reach for when a program is rejected: `--emit-nir` shows what the front end
produced, before any lowering has had a chance to hide it.

## Verify it yourself

    $ ./build/narval hello.nv
    hello

That block is the whole test for this page: the program runs and prints `hello`.

## Pitfalls

- Comments start with `#`. `//` is not a comment.
- Source is ASCII; non-ASCII bytes have broken the lexer in practice (an en-dash in a comment was
  enough).
- A closure with no parameters is written `| |`, with a space between the bars.
- Closure parameters carry their types: `|lo: int, hi: int|`.

## Next

-> [02 Language Basics](02-Language-Basics)
