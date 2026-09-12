# Getting Started

The smallest Narval program is a function and a call to `write`:

    def main(): None {
        write("hello");
    }

Run it with the compiler:

    $ narval hello.nv
    hello

Top-level statements run in order, and `def main` is invoked after them — so a program can set
things up at module scope and still have a main.

## The command line

    narval                    # the REPL
    narval prog.nv            # compile and run
    narval --build, -b        # compile for the current target, do not run
    narval --build=<target>   # compile for another target (ex: --build=xtensa)
    narval --object, -c       # compile to .o without linking
    narval -L <lib>           # link an extra library (ex: ./libfoo.so)
    narval --enabled-targets  # list the LLVM targets in this build

The targets this build knows about: aarch64, amdgcn, arm, avr, bpf, bpfeb, bpfel, hexagon,
loongarch64, mips, mips64, mipsel, msp430, native, nvptx, powerpc, powerpc64, riscv32, riscv64,
s390x, sparc, sparcv9, wasm32, wasm64, x86, x86-64, xtensa.

## Looking inside the compiler

    narval --emit-nir prog.nv           # the narval IR as codegen left it
    narval --emit-llvm -b prog.nv       # the LLVM IR after the middle-end
    narval --dump-passes prog.nv        # the IR after every lowering pass
    narval --explain-ownership prog.nv  # every drop decision, and why one was skipped

When a program is rejected, `--emit-nir` is what shows what the front end produced — before any
lowering has had a chance to hide it.

## Things to know before you write much

- Comments start with `#`. `//` is not a comment.
- Source is ASCII. Non-ASCII bytes have broken the lexer in practice; an en-dash inside a comment
  was enough.
- A closure with no parameters is written `| |`, with the space between the bars.
- Closure parameters carry their types: `|lo: int, hi: int|`.

Next: [Language Basics](02-Language-Basics).
