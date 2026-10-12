# Services

`svc` is how a logged-in seat talks to init. The reply is a line of text. The process Cap for that service stays inside init.

```text
svc status shell
shell running
```

## Role

Supervise a fixed list of programs: the twelve login seats, and five small ramdisk programs. Three of them show the policies. `bell` shows a notice. `chime` shows a beat, monotonic or civil. Power-off uses the same channel. There is no event bus. Civil time is UTC, not a cron string.

## Code

The table is `SERVICES` in `crates/userspace/init/src/main.rs`. Seventeen rows. The shell builtin is `svc_cmd` in `crates/userspace/shell/src/builtins.rs`. It `send`s on the init Cap (`0x8008`) and parks until the reply.

The payload after the kernel header is one byte of opcode, one byte of name length, then the name. Opcodes: status 1, start 2, stop 3, restart 4, shutdown 5, reboot 6, raise 7, drop 8, every 9, date 10, date set 11, at 12. `every` adds a little-endian `u64` millisecond count after the name. `0` means the row's compiled interval. `at` adds two bytes after the name: hour, then minute, both UTC. Date set sends the 19-byte text `YYYY-MM-DD HH:MM:SS` as the name. The kernel stamps the 20 bytes in front: admin, tty, debug id, session generation. The shell cannot set the admin byte.

| Name | Policy | Started at boot | What it is |
| --- | --- | --- | --- |
| `shell` … `shell12` | restart | yes | F1–F12. All twelve share the `shell` ELF. The argument is the console number. |
| `stamp` | once | yes | Exits 0. Init reaps it and leaves it down. |
| `probe` | restart | no | Exits 0 immediately. `svc start probe` is the backoff fixture. |
| `spare` | ignore | no | Exits 0. A start runs it one time. An exit does not bring it back. |
| `bell` | once | no | Bound to the notice `ring`. A rising edge starts it. It exits 0. |
| `chime` | once | no | A beat. Compiled interval 1000 ms. It sleeps one second, so a short interval overlaps and is skipped. `svc at` may also arm it. |

`stamp`, `probe`, `spare`, and `bell` live in `crates/userspace/util`. Each body is `return 0`. `chime` sleeps one second. They exist so the table has a once-service, a crash loop, an ignore row, a notice, and a beat.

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

`start` clears a previous stop and runs the program if it is down. If it is already up, the reply is still `<name> running`. One live task per name. `stop` Cap-kills it, reaps the Cap, sets a hold so a restart policy does not bring it straight back, and disarms a beat. The reply is `<name> stopped`. `restart` clears the hold and the backoff count, Cap-kills a live copy, and starts it now. A failed spawn is `no resource`.

A notice is a named bit. `ring` is the one shipped name. `svc raise ring` is the rising edge: `bell` starts if it is stopped, and the reply is `ring up`. Raising it again, while it is still up, replies `ring up` and does not start `bell` a second time. `svc drop ring` is the falling edge: `bell` is stopped and held, and the reply is `ring down`. The next raise is a new edge. An unknown notice is `unknown`. The notice carries no payload. Nothing outside the table is listening. A service cannot raise one. Serial lines are `[init] notice name=ring up` and `[init] start name=bell`.

A beat is a monotonic interval. `svc every 250 chime` arms `chime`. The reply is `chime armed`. The first run is 250 ms later, not now. If `chime` is still in its one-second sleep, init logs `[init] beat skip name=chime` and waits another interval. It does not start a second copy. `svc stop chime` disarms it. The armed interval is forgotten on reboot. The compiled 1000 ms is the number that remains, and it stays disarmed until the next `svc every` or `svc start`. A row with no interval, including every seat, answers `bad value`. The bounds are 250 ms through one day.

Civil time is a second clock. `Clock` stays milliseconds since boot. `svc date` prints `YYYY-MM-DD HH:MM:SS utc`, or `unset` when nothing has anchored the date. Any logged-in seat may read it. `svc date 2026-10-12 15:04:00` sets it, and only an admin may do that. There is no timezone and no leap second. Setting the date does not move `svc every`, sleep, or the login cool-down. The CMOS clock keeps the date across reboot. A zeroed chip boots as `unset`.

`svc at 15:04 chime` arms one fire per UTC day, on a row that can be a beat. The reply is `chime at`. The current minute may fire. If `chime` is already running, init logs `[init] at skip name=chime` and does not start a second copy. The fire line is `[init] at name=chime`. `svc stop chime` disarms this too. The armed minute is forgotten on reboot. If the date is unset, init logs `[init] date unset` once and does not fire.

```text
svc raise ring
svc drop ring
svc every 250 chime
svc date
svc date 2026-10-12 15:04:00
svc at 15:04 chime
```

`raise`, `drop`, `every`, date set, and `at` are admin-only, same as `start`. Reading the date is not.

A restart-policy child that exits on its own is started again. If it lived under two seconds, init waits before the next spawn: 0 ms the first time, then 250, 500, 1000, and 2000 ms. A life of two seconds or more clears that count. The serial line is `[init] backoff name=probe ms=250`. `svc restart` does not take that delay. Init writes those lines to the serial log only. It shares tty 0 with F1, so it stays off the glass.

Init is created with the admin credential, which is what lets it spawn a program that is not a seat. `stamp`, `probe`, and `spare` are started with an empty token list and the console grant only. They can print. They hold no cards, no keyboard, and no loader. Seats are the exception: the kernel gives them the pre-login grants and no tokens, and only init may spawn the names `shell` through `shell12`.

The kernel has one pending spawn. Init starts the autostart rows, then logs `[init] ready`. A spawn that arrives while that slot is busy is `NoResource`.

`shutdown` and `reboot` are the same RPC, admin only. Init Cap-kills every running service except the sender's own seat, syncs galfs, wipes the volume key, then calls `power`. The sender stays parked until the machine is off. If the firmware returns, the reply is `the machine stayed up`, and init brings the autostart restart rows back.

## Contract

* The operator's handle is the reply text. Init keeps every service Cap.
* Init may hold 16 process Caps. The boot set is the twelve seats. `stamp` exits and frees its Cap. `probe`, `spare`, `bell`, and `chime` are not started at boot.
* v1 keeps the table in the init binary. `/etc/init` is not consulted.
* Power stays on init while init is alive. An admin shell receives Power only when init is not running. With no init, `svc` prints `no init`.
* Killing init from a user program is `AccessDenied`.

## What to change

A new service is a ramdisk ELF plus a row in this table. The steps, the grant the child actually receives, and the rebuild are on [[Adding a service]]. `svc` already forwards whatever name you type.

A new opcode appends after `at` (12) and stays stable once it ships. A new notice is a name in `NOTICE_NAMES` plus a row whose `notice` field matches it, in the same change as this page. A beat is a row with a non-zero `every_ms` and policy `once`. That same row is what `svc at` will arm. A second shutdown path from the shell straight to `power` would skip the Cap-kill and the sync.

## Tests

`shell_svc_status_typing_e2e` types `svc status shell` and expects `shell running`. `init_test_passes` (`bin/test-init`) checks a logged-out send (`AccessDenied`), a non-admin `status shell2`, a non-admin `stop shell2` (`access denied`, seat stays live), `start probe` producing `[init] backoff name=probe ms=250`, a non-admin `raise ring`, one start of `bell` per rising edge, and a 250 ms `chime` that logs a beat and then a skip. It then sets the date to 2026-10-12 15:04:00, refuses that set from a non-admin seat and from a logged-out task, and arms `svc at 15:04 chime`, which logs `[init] at name=chime`. Shutdown is `shell_shutdown_reaches_init`, `shutdown_test_powers_off`, and `test-reboot`.

## Related

[[Session]] · [[Adding a service]] · [[Init and seats]] · [[Shell]] · [[First session]] · [[Network]] · [[Sealed disk]]

Written from [`docs/PROCESS.md`](https://github.com/linuts/galexy.os/blob/master/docs/PROCESS.md) → Init, and `crates/userspace/init/src/main.rs`.
