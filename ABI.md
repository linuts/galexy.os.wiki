# ABI

`crates/galexy-abi` is the only surface the kernel and ring 3 share. If a program can depend on it, it is listed here. Argument layouts live in the crate's doc comments. This page is the index.

## Role

Tell a program, and a kernel change, what is frozen.

* **Stable** — number, registers, and meaning stay through `v1.0`. Changing one is an ABI bump.
* **Experimental** — may grow arguments inside a named milestone. In-tree programs update in the same change. `spawn` is the one you will touch.
* **Template** — `cap_info` exists to prove the machinery. It comes out at ABI 1.0.

## Code

The dispatch table is `SYSCALLS` in `crates/galexy-abi`. A host test asserts there are no gaps and no duplicates. Appending a number is allowed. Inserting one is not. The table is capped at 64 entries. Today the last number is 33 (`futex`).

## How it is reached

The program puts the syscall number in `rax` and the arguments in `rdi`, `rsi`, `rdx`, `r8`, `r9`, `r10`. The kernel returns the payload in `rax` and a flag in `rdx` (`1` ok, `0` error). `rcx` and `r11` are clobbered by `syscall` / `sysret`. Rust sees that pair as `SyscallResult { ok, value }`.

A bad buffer is `BadBuffer`. A bad handle is `BadCap`. The kernel does not fault the caller for a bad argument.

## Contract

| # | Call | Status |
| --- | --- | --- |
| 0 | `exit` | stable |
| 1 | `yield` | stable |
| 2 | `write` | stable |
| 3 | `cap_info` | template |
| 4–6 | `open`, `read`, `close` | stable |
| 7 | `spawn` | experimental |
| 8–15 | `power`, `create`, `remove`, `grant`, `revoke`, `pipe`, `give`, `seek` | stable |
| 16 | `user` | experimental as a multiplex; existing ops stay put |
| 17–22 | `rename`, `truncate`, `stat`, `sync`, `share`, `unshare` | stable |
| 23–30 | `wait`, `kill`, `sleep`, `map`, `clock`, `channel`, `send`, `recv` | stable |
| 31–33 | `thread_spawn`, `thread_exit`, `futex` | stable since Milestone 70 |

Error codes append from 1. The names you will see: `BadCap`, `AccessDenied`, `BadBuffer`, `Unsupported`, `BadValue`, `NotFound`, `NoResource`, `Interrupted`, `Locked`, `TimedOut`. An unknown code decodes as `Unsupported`.

`spawn`'s `r10` grant word, because you will meet it in the shell:

| Bit | Value | Meaning |
| --- | --- | --- |
| query | 1 | Files snapshot |
| wait | 2 | Park until the child exits |
| inherit | 4 | Session tokens |
| keyboard | 8 | Seat keys, for `nano` |
| with caps | 16 | Move file caps (pipelines) |
| no fg | 32 | Background |
| loader | 64 | Child may spawn |

The rights mask sits in bits 8..15. File-slot nibbles sit in bits 16..23. Any other bit is `BadValue`.

Every user ELF links at `USER_IMAGE_BASE` (`0x0000_0C80_0000_0000`). The loader accepts `PT_LOAD`s inside a 512 MiB window from there. There is no user ASLR.

## What to change

A stable row moves only with all of these in one change: `galexy-abi`, this page's source in `docs/ABI.md`, the DESIGN syscall section, and the `galexy-rt` or shell wrapper. The pull-request template asks for that on purpose.

Query text (`tasks`, `files`, `dmesg`) is unstable. Field names are informational.

## Tests

`cargo test -p galexy-abi` pins the numbers. Boot tests for individual calls are named on the pages that own them ([[Syscalls]], [[Scheduling]], [[Loader]]).

## Related

[[Model]] · [[Capabilities]] · [[Syscalls]]

Written from [`docs/ABI.md`](https://github.com/linuts/galexy.os/blob/master/docs/ABI.md).
