# Services

`shutdown` does not talk to the firmware. It asks init. So does `svc`.

## Role

Give the operator a small service table and a single place that powers the machine off, with the disk sealed first.

## Code

The table and the restart policy live in `crates/userspace/init`. The shell command is a `send` on the init Cap (`0x8008`) and a park until the reply. The kernel stamps a header: whether this seat is admin, which tty, the debug id, the session generation.

Ops in that payload: status 1, start 2, stop 3, restart 4, shutdown 5, reboot 6.

## How it is reached

`svc status` is open to any logged-in seat. `svc start`, `stop`, and `restart` require the admin bit in that header. The kernel sets the bit. The shell cannot set it for itself.

`shutdown` and `reboot` are admin-only as well. Init asks the kernel `power` syscall. The kernel syncs galfs, wipes the volume key, then tries ACPI S5 or the reset register. If the firmware ignores the request, the call returns `Unsupported` and the machine is still up.

A service is `restart`, `once`, or `ignore`. A seat that crashes is restarted with backoff so a panic loop does not spin. `bin/test-init` checks the delay.

There is no `/etc/init`. The table is fixed in the init binary. That is the v1 choice.

## Contract

* Operators never hold a raw service Cap. They hold a reply from init.
* Power stays on init while init is alive. An admin shell receives Power only when init is not running.
* The last logout and a power-off both drop the volume key from RAM.

## What to change

A new service is a row in init's table and a name `svc` already forwards. A new opcode appends to the header's op list and stays stable once it ships. Do not add a second shutdown path from the shell straight to `power`.

## Tests

`shell_shutdown_reaches_init`, `test-init`, `shutdown_test_powers_off`, `test-reboot`.

## Related

[[Session]] · [[Init and seats]] · [[Login]] · [[Sealed disk]]

Written from [`docs/PROCESS.md`](https://github.com/linuts/galexy.os/blob/master/docs/PROCESS.md) → Init.
