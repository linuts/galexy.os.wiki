# Services

`svc` is how a logged-in seat talks to init. The reply is a line of text. The process Cap for that service stays inside init.

```text
svc status shell
shell running
```

## Role

Supervise a fixed list of programs: the twelve login seats, and three small ramdisk programs that show the three policies. Power-off uses the same channel.

## Code

The table is `SERVICES` in `crates/userspace/init/src/main.rs`. Fifteen rows. The shell builtin is `svc_cmd` in `crates/userspace/shell/src/builtins.rs`. It `send`s on the init Cap (`0x8008`) and parks until the reply.

The payload after the kernel header is one byte of opcode, one byte of name length, then the name. Opcodes: status 1, start 2, stop 3, restart 4, shutdown 5, reboot 6. The kernel stamps the 20 bytes in front: admin, tty, debug id, session generation. The shell cannot set the admin byte.

| Name | Policy | Started at boot | What it is |
| --- | --- | --- | --- |
| `shell` … `shell12` | restart | yes | F1–F12. All twelve share the `shell` ELF. The argument is the console number. |
| `stamp` | once | yes | Exits 0. Init reaps it and leaves it down. |
| `probe` | restart | no | Exits 0 immediately. `svc start probe` is the backoff fixture. |
| `spare` | ignore | no | Exits 0. A start runs it one time. An exit does not bring it back. |

`stamp`, `probe`, and `spare` live in `crates/userspace/util`. Each body is `return 0`. They exist so the table has a once-service, a crash loop, and an ignore row.

## How it is reached

Any logged-in seat may ask:

```text
svc status shell
svc status stamp
svc status probe
```

The answer is `<name> running` or `<name> stopped`. An unknown name is `unknown`. `svc` with no name, or a name with a space, prints the usage line and does not call init.

`svc start`, `svc stop`, and `svc restart` require the admin bit. A non-admin seat gets `access denied`, and the service is left as it was. A logged-out task cannot send at all: the kernel returns `AccessDenied` before init reads the message.

```text
svc start probe
svc stop shell2
svc restart shell
```

`start` clears a previous stop and runs the program if it is down. If it is already up, the reply is still `<name> running`. One live task per name. `stop` Cap-kills it, reaps the Cap, and sets a hold so a restart policy does not bring it straight back. The reply is `<name> stopped`. `restart` clears the hold and the backoff count, Cap-kills a live copy, and starts it now. A failed spawn is `no resource`.

A restart-policy child that exits on its own is started again. If it lived under two seconds, init waits before the next spawn: 0 ms the first time, then 250, 500, 1000, and 2000 ms. A life of two seconds or more clears that count. The serial line is `[init] backoff name=probe ms=250`. `svc restart` does not take that delay. Init writes those lines to the serial log only. It shares tty 0 with F1, so it stays off the glass.

Init is created with the admin credential, which is what lets it spawn a program that is not a seat. `stamp`, `probe`, and `spare` are started with an empty token list and the console grant only. They can print. They hold no cards, no keyboard, and no loader. Seats are the exception: the kernel gives them the pre-login grants and no tokens, and only init may spawn the names `shell` through `shell12`.

The kernel has one pending spawn. Init starts the autostart rows, then logs `[init] ready`. A spawn that arrives while that slot is busy is `NoResource`.

`shutdown` and `reboot` are the same RPC, admin only. Init Cap-kills every running service except the sender's own seat, syncs galfs, wipes the volume key, then calls `power`. The sender stays parked until the machine is off. If the firmware returns, the reply is `the machine stayed up`, and init brings the autostart restart rows back.

## Contract

* The operator's handle is the reply text. Init keeps every service Cap.
* Init may hold 16 process Caps. The boot set is the twelve seats. `stamp` exits and frees its Cap. `probe` and `spare` are the room left in that ceiling.
* v1 keeps the table in the init binary. `/etc/init` is not consulted.
* Power stays on init while init is alive. An admin shell receives Power only when init is not running. With no init, `svc` prints `no init`.
* Killing init from a user program is `AccessDenied`.

## What to change

A new service is a ramdisk ELF plus a row in this table. The steps, the grant the child actually receives, and the rebuild are on [[Adding a service]]. `svc` already forwards whatever name you type.

A new opcode appends after reboot and stays stable once it ships. A second shutdown path from the shell straight to `power` would skip the Cap-kill and the sync.

## Tests

`shell_svc_status_typing_e2e` types `svc status shell` and expects `shell running`. `init_test_passes` (`bin/test-init`) checks four things: a logged-out send is `AccessDenied`, a non-admin `status shell2` is answered, a non-admin `stop shell2` is `access denied` and the seat stays live, and `start probe` produces `[init] backoff name=probe ms=250`. Shutdown is `shell_shutdown_reaches_init`, `shutdown_test_powers_off`, and `test-reboot`.

## Related

[[Session]] · [[Adding a service]] · [[Init and seats]] · [[Shell]] · [[First session]] · [[Network]] · [[Sealed disk]]

Written from [`docs/PROCESS.md`](https://github.com/linuts/galexy.os/blob/master/docs/PROCESS.md) → Init, and `crates/userspace/init/src/main.rs`.
