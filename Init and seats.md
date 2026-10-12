# Init and seats

Init is the first ring-3 program and the orphan root. The twelve F-keys are its children. You do not spawn a shell. You press a key.

## Role

Keep a logged-out seat on every console, restart one that exits, and be the parent of last resort when a process Cap would otherwise have nobody to wait for it.

## Code

The program is `crates/userspace/init`. The kernel spawn of that first process is `sched/spawn.rs` (`spawn_init`). Seat names `shell`, `shell2`, … `shell12` are recognized by `is_console_shell_name`. They share the `shell` ELF on the ramdisk.

Init's control channel is Cap index `0x8008`. The first `channel` call init makes becomes that endpoint. The kernel stamps a 20-byte header on each message: admin bit, tty, debug id, session generation, then the user payload.

## How it is reached

Boot starts init, then init starts the seats, pinned to the BSP, logged out, with pre-login grants and no tokens. The login banner shows a 1-based tty number. F1 paints `shell`. The keyboard interrupt only stores which console is visible. The main loop paints that grid. See [[Screen]].

If a seat exits, init respawns it logged out. Orphaned children are reparented to init, and their process Caps move with them, so someone can still wait and reap.

The same table holds three programs that are not seats. `stamp` runs once at boot and exits. `probe` and `spare` stay down until `svc start`. The policies, the replies, and the 16-Cap ceiling are on [[Services]].

Typing `shell` at the prompt is refused. Those names are reserved so a user cannot start a second keyboard-less shell that spins.

## Contract

* At most one init. If init itself exits, that is a panic: there is no orphan root left.
* Killing init from a user program is `AccessDenied`.
* Seats boot logged out on every F-key. Nothing is inherited from the previous session.
* `shutdown` and `reboot` go through init. They do not poke the firmware from the shell. See [[Services]].

## What to change

A new supervised child belongs in init's table, with a restart policy. The program, the row, and the rebuild are on [[Adding a service]]. The kernel's job is the Cap transfer and the control channel. The policy lives in the init program, where a bug is a ring-3 bug.

## Tests

`orphan_test_passes`, `test-init`, `shell_shutdown_reaches_init`, `shell_nested_spawn_refused_e2e`.

## Related

[[Session]] · [[Services]] · [[Jobs]] · [[Boot]]

Written from [`docs/PROCESS.md`](https://github.com/linuts/galexy.os/blob/master/docs/PROCESS.md).
