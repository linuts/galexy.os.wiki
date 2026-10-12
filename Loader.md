# Loader

A program is an ELF. It comes from the ramdisk, or it comes from a galfs file the caller is allowed to read. Both paths go through the same checker before a single page is mapped.

## Role

Turn a name into a ring-3 task, and refuse a hostile image with an error code.

## Code

`sched/loader.rs` validates and maps. `sched/ramdisk.rs` is the tar baked into the boot image. `sched/spawn.rs` (`read_spawn_file`, `drain_spawn`) loads a galfs path on the kernel's main loop, where the kernel page tables are current.

## How it is reached

`spawn` takes the loader Cap. The name is at most 64 bytes.

* No `/` in the name: look up a ramdisk label (`hello`, `rustc`, `shell`). `file_name_ok` is the character check. The F-key names `shell` through `shell12` share the `shell` ELF.
* A `/` in the name: treat it as a galfs path (`/hello`). The shell rewrites `./hello` from the login directory into `/hello`, because galfs rejects `.` and `..`. The bytes are read with the caller's tokens, capped at 16 MiB, then `validate_elf`.

The parent is parked until the main loop finishes the load. It receives a process Cap. The shell usually then Cap-waits so the prompt returns when the child exits. A bare name with no arguments drops that Cap and returns as soon as the load succeeds, which is why `hello` comes back to the prompt while the program is still running.

A live task already using that name is `NoResource`. One `hello` at a time.

## Contract

`validate_elf` checks class, machine, type, program-header bounds, `filesz ≤ memsz`, the 512 MiB user window, and the entry point sitting inside an executable segment. Write plus execute is refused. Overlapping `PT_LOAD`s are refused. A truncated image is `BadValue` or `BadBuffer`, not a panic.

A path outside the caller's tokens is `AccessDenied`. A path whose leaf is the ramdisk name `hello` is still a galfs file, because the name contains `/`. Creating a file whose whole name is the bare label `hello` is `Unsupported`, so the sample program cannot be shadowed.

The child starts with the console of the parent. Grants are whatever `r10` asked for, masked by what the parent itself holds. Power stays with init while init is alive. The loader grant is a parent decision. The shell's policy is on [[Shell]].

## What to change

A new image format does not sneak in beside ELF. Extend `validate_elf` and add a case to `test-badelf`. A new place a program can come from should still snapshot the caller's tokens first, then check the bytes, then map.

Linking happens before this. `gxld` writes the ELF. The loader only runs it. See [[gxld]].

## Tests

`badelf_test_passes`, `ramdisk_test_passes`, `realprogram_test_passes`, `shell_run_hello_typing_e2e`, `rustc_hello_typing_e2e`.

## Related

[[Kernel]] · [[Memory]] · [[Shell]] · [[Capabilities]]

Written from [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md) → Hostile ELF images, and the spawn path in `sched/spawn.rs`.
