# Runtime

A Galexy program is a static ELF linked at a fixed address. It talks to the kernel through `galexy-abi`. `galexy-rt` is the small runtime under that. `std` is the same idea, with the Rust standard library's platform layer filled in for this OS.

## Role

Give a Rust program `println!`, files, threads, and `Command` without pretending the kernel is Linux.

## Code

| Piece | Where |
| --- | --- |
| Syscall wrappers, allocator over `map` | `crates/userspace/galexy-rt` |
| Target | `targets/x86_64-unknown-galexy.json` (`os = "galexy"`, `panic = abort`) |
| `std` platform layer | `std-pal/`, installed into the pinned nightly by `scripts/galexy-std-sysroot.py` |
| Build the sysroot | `cargo xtask sysroot` |

Userspace crates build with that JSON target and `-Zbuild-std`. They do not build as `x86_64-unknown-none`.

## How it is reached

`println!` writes the console Cap. `std::fs` is `open` / `read` / `write` / `seek` on galfs. `std::thread` is `thread_spawn`: same address space, same file table, a new stack, join via `wait` on the process Cap. `std::sync` parks on `futex`. `Command` spawns with `SPAWN_INHERIT` and the query grant, and it does not pass the loader down. That is why `gxld`, started by `rustc`, can write the output file and cannot itself spawn.

`rt::cleanup` runs at exit and closes file caps. Standard I/O is not a `File`. `Command::output` reads the child's pipe to EOF before it waits, which is what lets the linker see a real end of file.

Arguments arrive as the NUL-separated blob from `spawn`. There is no environment vector.

## Contract

* The image base is `USER_IMAGE_BASE`. See [[ABI]].
* `panic = abort`. A panic ends the process. Unwinding is not linked.
* Thread stacks default to 16 pages. The compiler's threads may ask for 17 MiB. The process leader stays on the small stack the loader built.
* `Map` is the heap. The cap is 1 GiB per task.

## What to change

A new `std` feature needs a PAL function and a syscall, in that order. If the syscall does not exist, do not paper over it with a Linux shim. The nightly pin moves only when you mean to port `std-pal/` again. It is a handful of files, and it is the kind of thing that breaks quietly between nightlies.

Host builds of user programs do not pass `--sysroot` pointing at a Galexy tree. The on-OS compiler is the one that uses that sysroot. See [[rustc]].

## Tests

`shell_stdmin_typing_e2e`, `test-std`, `test-thread`, `test-futex`.

## Related

[[gxld]] · [[rustc]] · [[ABI]] · [[Loader]]

Written from [`docs/RUSTC.md`](https://github.com/linuts/galexy.os/blob/master/docs/RUSTC.md) and `crates/userspace/galexy-rt`.
