# Login

A password proves which actor you are. It does not hand you the machine. You get `RIGHT_ALL` on your own root, and the cards that were shared with that home. Power, the loader, and everyone else's files stay where they were.

## Role

Turn a name and a passphrase into a session on one seat, and end that session when the person walks away, fails too often, or types `logout`.

## Code

`sched/spawn.rs` holds `task_login`, `task_logout`, `task_passwd`, and the idle scan. `sched/lockout.rs` counts misses. Password hashing lives in `galexy-crypto` (PBKDF2-HMAC-SHA256), called before any galfs lock is taken. The actor record, including the stored iteration count, is in `sched/galfs.rs`. The prose source is [`docs/AUTH.md`](https://github.com/linuts/galexy.os/blob/master/docs/AUTH.md).

## How it is reached

A fresh volume's account is `admin` / `admin`. The first successful login must `passwd` before mutating galfs. `must_change` is a kernel flag. A shell check cannot skip it.

The password prompt shows stars. Ctrl-C cancels it. A paste that does not fit is refused. Serial and `dmesg` record `[auth] passwd user=admin` and never the bytes.

Five misses lock the actor and the tty (`Locked`). The idle clock is 5 minutes of no keys on a logged-in shell (`IDLE_LOGOUT_MS`). The seat stays, and the serial line is `[auth] idle lock`. The password opens it. Init does not respawn that seat.

While the shell Cap-waits on a foreground child, that clock pauses. It resumes when the child exits, or it fires anyway after 15 minutes without a key (`FOREGROUND_IDLE_MS`). Typing in `nano` counts, because keys on that tty stamp every thread on the seat. A command left running with nobody there still logs the shell out. The child keeps the cards it already inherited until it exits.

Login and logout bump a session generation. That number is an audit counter. It is not a capability.

A fresh disk has no passphrase. The first seat chooses one and confirms it, and that call formats the image. A later boot asks `Volume passphrase:` before `Login as:`. Other seats that asked before the choice can press Enter once the volume is open. Test kernels unlock with `galfs` themselves. A wrong passphrase keeps the RAM table and refuses disk sync. Admin changes it later with `volpass`, which re-wraps the volume key. The last logout and power-off zero the volume key in RAM.

## Contract

* Hashes are PBKDF2. The count is stored per actor (GALF v12). Test and TCG boots write 10 000. A `--release` kernel under KVM writes 100 000. `passwd` re-derives at the current default. The volume KEK stays at 10 000.
* Compare in constant time. Wipe the stack buffers on every path, including errors.
* Non-admin sessions have no Power grant. `shutdown` from eve is `AccessDenied`.
* `su` replaces the caller's tokens with `RIGHT_ALL` on the target. A seat born as admin can `su admin` to come back. `born_admin` survives `su` away and clears on logout.
* Lockout and the idle lock share `timer_ticks`. There is no wall clock.

## What to change

A new session rule belongs next to `task_login`, with an `[auth]` line that names the actor and not the secret, and a boot test. Do not hash while holding `THREADS` or the galfs table. `test-lockgrow` exists because that order deadlocked once.

## Tests

`users_test_passes`, `mustchange_test_passes`, `lockout_test_passes`, `idle_test_passes`, `unlock_test_passes`, `shell_must_change_typing_e2e`, `shell_password_paste_typing_e2e`, `audit_strings`.

## Related

[[Session]] · [[Demo]] · [[Sealed disk]] · [[Scheduling]]

Written from [`docs/AUTH.md`](https://github.com/linuts/galexy.os/blob/master/docs/AUTH.md).
