# Adding a service

A service is a ramdisk program whose name is a row in init. You add one by editing the tree and rebuilding the boot image. The running system has no install command, and `/etc/init` is not read.

`rustc hello.rs -o /hello` and then `/hello` starts a job of the shell. Init does not supervise it. `svc status hello` answers `unknown`.

The walkthrough below adds `beacon`: a program that prints a line, sleeps, and keeps doing that until `svc stop`.

## Role

Give init one more child it can start, stop, and restart by name, with a policy for what happens when that child exits.

## Code

Three places, and the same name in each.

| Edit | Where |
| --- | --- |
| The program | `crates/userspace/util/src/bin/beacon.rs`, plus a bin target in that crate's `Cargo.toml` |
| The row | `SERVICES` and `LIVE` in `crates/userspace/init/src/main.rs` |
| The ramdisk | already covered: `crates/runner/build.rs` packs every ELF from the `util` package |

`svc` itself stays as it is. The builtin forwards whatever name you type.

## How it is reached

**1. Write the program.** Match `stamp` and `nap`: `no_std`, `no_main`, `galexy_rt::entry!`.

```rust
#![no_std]
#![no_main]

use galexy_rt::{entry, sleep_ms, write_console};

entry!(main);

fn main() -> i32 {
    loop {
        write_console(b"beacon\n");
        let _ = sleep_ms(3_000);
    }
}
```

Add a bin target next to `stamp` in `crates/userspace/util/Cargo.toml`, with `name = "beacon"` and `path = "src/bin/beacon.rs"`.

The package already links at `USER_IMAGE_BASE` with `--no-pie`. The ELF's file name is the ramdisk label. `cargo build -p util` emits `beacon`, and the runner copies that file into the boot tar.

A separate crate works too. It then needs a workspace member line, an entry in `NOSTD_PACKAGES` inside `crates/runner/build.rs`, and a `build.rs` with the same `--image-base` and `--no-pie` lines as `crates/userspace/hello/build.rs`.

**2. Add the row.** `SERVICES` and `LIVE` are the same length. Move both when you add a name.

```rust
const SERVICES: [Svc; 18] = [
    // the seventeen rows already in the file, then:
    row(b"beacon", 0, RESTART, false),
];

static LIVE: [Live; 18] = [const { live() }; 18];
```

`row` fills the notice and the beat interval with empty and zero. A notice or a beat is a different kind of row; [[Services]] is the contract. `arg` stays `0`. A nonzero argument is a seat's console number: init passes it as the program's argv, and shutdown uses it to spare the caller's seat. `RESTART` brings the program back after an unexpected exit. `autostart: false` leaves it down until an admin types `svc start beacon`. The other two policies are `ONCE` (run, then stay down, which is what `stamp` does at boot) and `IGNORE` (a start runs it once, and an exit does not bring it back, which is `spare`).

The name is the ramdisk label, byte for byte. `shell` through `shell12` are reserved for the F-keys. Sixty-four bytes is the task-name cap. The status line is built in a 48-byte buffer, so a short name is the one that comes back whole.

**3. Rebuild and boot.**

```sh
cargo run --release -- --display
```

Log in as `admin`. The service is stopped, because it does not autostart:

```text
svc status beacon
beacon stopped
svc start beacon
beacon running
```

`beacon` then appears on F1 every three seconds. Stop it with `svc stop beacon`. The reply is `beacon stopped`, and the restart policy leaves it down until the next `svc start` or `svc restart`.

## Contract

* Init starts the program with an empty argument list, the console grant, and an empty token list. It can print. It holds no cards, no keyboard, no loader, and no query grant, so it cannot open a file or spawn a child.
* The child inherits init's tty, which is tty 0. `write_console` paints on F1, on the same budget as that seat. Init's own log lines stay on the serial port. A service's lines do not.
* One live task per name. While `beacon` is running, typing `beacon` at the shell answers `beacon: busy`.
* A missing ELF makes `svc start` answer `no resource`. The shell's own spawn of that name answers `command not found`.
* Init holds at most 16 process Caps. Twelve are the seats. A `once` program that exits returns its Cap. A long-running row holds one for as long as it runs. `MAX_PROC_CAPS` stays 16.
* `svc stop` Cap-kills the service. Ctrl-C on the shell does not. The service is not a job of the seat.
* A fast exit under a restart policy backs off: 0 ms, then 250, 500, 1000, and 2000 ms. Sleeping past two seconds, as the loop above does, clears that count. See [[Services]].

## What to change

A program that must read a file or start another program needs a different grant word in `spawn_svc`. The table row cannot pass `SPAWN_INHERIT`, the query grant, or the loader. Handing out init's admin cards is a policy change, and it belongs in that function with a reason.

A program that must read the keyboard is a seat, or a job the shell waits for (`nano`). A service has no keyboard grant.

Leave the shell builtin alone unless the opcode list grows. A new opcode appends after reboot in `crates/galexy-abi` and stays stable once it ships.

## Tests

Boot the image and type `svc status beacon` before and after `svc start`. The existing suite still has to pass: `init_test_passes` and `shell_svc_status_typing_e2e`. A policy you depend on gets an assertion beside the probe backoff check in `crates/galexy-os/src/bin/test-init.rs`.

## Related

[[Services]] · [[Init and seats]] · [[Runtime]] · [[Shell]] · [[Build]]

Written from `crates/userspace/init/src/main.rs`, `crates/userspace/util`, and `crates/runner/build.rs`.
