# Model

Read this before you change a syscall. Galexy is easier to extend when you keep one rule in your head: a name is not authority.

## Role

Two kinds of handle run the whole machine.

* A **capability** is a kernel handle. Console, keyboard, loader, a file, a pipe, a process you spawned. You can `give` one to another task. You cannot look one up by guessing a number.
* A **token** is a galfs card. It names an object and a rights mask. Login installs `RIGHT_ALL` on your own root. `grant` installs a narrower card on someone else.

A path (`/Desktop/notes`, `/admin@Desktop`) is how you *say* which object. There is no slash after `@`. The token is how the kernel decides you may touch it. A process name (`hello`, `shell2`) is a label on screen. Waiting and killing go through a process Cap.

There is no ambient uid that makes every syscall yours. There is no file-descriptor table shared with the world. There is no `kill(pid)`.

## Code

| Idea | Where it lives |
| --- | --- |
| Cap word, rights, syscall numbers | `crates/galexy-abi` |
| Process Caps, spawn, wait | `crates/galexy-os/src/sched/spawn.rs` |
| Tokens, paths, the disk table | `crates/galexy-os/src/sched/galfs.rs` |
| What a program is allowed to call | `docs/ABI.md` |

## How it is reached

Boot starts init. Init starts a shell on each F-key, logged out, holding almost nothing. A password login fills in that shell's `fs_root` and its tokens. From then on, every galfs syscall walks with those tokens. Every spawn copies a Cap back to the parent. Drop the Cap and you drop the relationship.

## Contract

* A syscall that dislikes its arguments returns a `SysError`. It does not panic the kernel.
* Caps are a kernel grant intersected with the handle the task actually holds.
* Bare programs (`hello` with no arguments) keep the parent's root for path context and receive an empty token table.
* Utilities and a named program with arguments inherit the session. A galfs path with arguments inherits too, and it does not receive the loader. The ramdisk program `rustc` does, so it can start `gxld`. See [[Shell]].

## What to change

If you add a way to reach a resource, decide which handle it is. A device or a task is a Cap. A file in someone's tree is a token. If you find yourself keying the operation off a debug id or a raw name, stop and read [[Capabilities]].

## Tests

`capforge_test_passes` refuses a forged Cap. `cards_test_passes` and the host tests in `galexy-galf` cover confused-deputy rules for tokens. `negative_test_passes` covers a logged-out seat.

## Related

[[Capabilities]] · [[ABI]] · [[galfs]] · [[Session]]

Written from [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md), [`docs/PROCESS.md`](https://github.com/linuts/galexy.os/blob/master/docs/PROCESS.md), and [`docs/GALFS.md`](https://github.com/linuts/galexy.os/blob/master/docs/GALFS.md).
