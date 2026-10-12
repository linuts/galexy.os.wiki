# Serial and dmesg

COM1 is the wire. `dmesg` is the same lines, saved in a ring, readable after you log in.

## Role

Give a headless boot somewhere to type, and give a reviewer a log that contains the audit trail and never a password.

## Code

`drivers/serial.rs` prints. `drivers/dmesg.rs` is the ring behind the dmesg Cap (`0x8007`). `cargo run` without `--display` attaches your terminal to this port.

Kernel lines use `serial_println!`. The visible console is mirrored to COM1 as well, so the login prompt and the kernel log share one stream. Seats you are not looking at are not mirrored.

## How it is reached

Boot messages, `[auth]` lines, `[sched]` lines, and the `[watchdog]` dump all come out here. After login, `dmesg` reads the ring through the query Cap. That read requires the query grant, which a logged-in shell has and a logged-out one does not.

`cargo test -p runner --test audit_strings` fails the build if the word `password` shows up on a serial line. Audit lines name the actor, the path, the rights mask, or the target task.

## Contract

* No password byte, volume passphrase, or hash is printed. Not on failure, not on success.
* Repeated `login fail` lines collapse in the ring so a lockout cannot flood it.
* A headless session shares the terminal with the QEMU monitor. Ctrl-A, then X, quits. See [[Build]].

## What to change

New audit lines go through the existing printer and follow the same shape: a tag, then `key=value` fields, no secrets. If you add a line a test looks for, quote the exact string. The demo's `[auth] grant` line is one of those.

## Tests

`audit_strings`, `audit_console_test_passes`, `shell_secret_prompt_typing_e2e`, `uart_console_login_e2e`.

## Related

[[Drivers]] · [[Screen]] · [[Login]] · [[Threats]]

Written from [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md) and [`docs/AUTH.md`](https://github.com/linuts/galexy.os/blob/master/docs/AUTH.md).
