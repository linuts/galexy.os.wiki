# Syscalls

Ring 3 asks. The kernel answers with `rax` and `rdx`. The path from the `syscall` instruction to a Rust function is short on purpose, and it stays short.

## Role

Validate the handle, validate every user pointer, then do the work. A bad argument is a `SysError`. The kernel does not panic because a program passed one.

## Code

`arch/syscall.rs` is the instruction-level entry and the `sysret` tail. `sched/syscalls.rs` is the table of Rust functions. Numbers and structs live in `crates/galexy-abi`. The index of what is stable is [[ABI]].

## How it is reached

`rax` selects the function. The arguments arrive in `rdi`, `rsi`, `rdx`, `r8`, `r9`, and `r10`, as that call documents. User buffers are walked in the caller's page tables before any byte is copied. When SMAP is on, the copy is wrapped in `stac` / `clac` inside `arch/user_copy.rs`.

The return path reloads the user data segments. Spectre v1 masking covers the syscall number and Cap indexes. That is the extent of the speculative-execution work. [[Threats]] records the rest as waived for this guest.

Calls that might block (keyboard, pipe, sleep, wait, futex, virtio) park the thread and return to the scheduler. They do not spin. See [[Scheduling]].

## Contract

* The interrupt flag stays off only for the check-and-copy prefix that cannot allocate and cannot take a lock a timer also needs. The lock order is [[Sync]].
* `write` to the console is budgeted at 512 bytes per tick per task, so one seat cannot paint the others off the screen.
* `write` to a galfs file lands at the cursor. A pipe write is unchanged.
* `read` returns 0 for end of file, no key, or an empty request, depending on the Cap.
* Reserved caps (`close` on the console, for example) are `BadCap`.
* `power` is real. It syncs the disk and wipes the volume key before it asks the firmware to shut down or reset. Killing init is `AccessDenied`.

The full number table is on [[ABI]]. `spawn` is the experimental one. Its rules are on [[Loader]] and [[Shell]].

## What to change

Add a syscall by appending. Then update `galexy-abi`, `docs/ABI.md`, the DESIGN syscall section, and the userspace wrapper together. If the call blocks, park. If it takes a user pointer, walk it. If it needs a grant (loader, power, query, keyboard), check `task_granted` as well as the Cap rights.

## Tests

`syscall_test_passes` is the broad gate. Individual calls have their own kernels: `test-open`, `test-pipe`, `test-seek`, and the rest listed from [[Tests]].

## Related

[[Kernel]] · [[ABI]] · [[Capabilities]] · [[Sync]]

Written from [`docs/ABI.md`](https://github.com/linuts/galexy.os/blob/master/docs/ABI.md) and [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md) → syscalls.
