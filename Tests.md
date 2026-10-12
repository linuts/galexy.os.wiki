# Tests

Every subsystem page on this wiki ends with the test that should go red. This page is how you run them, and where a new one goes.

## Role

Make a kernel change prove itself in QEMU, not in a paragraph.

## Code

| Suite | Command |
| --- | --- |
| Host | `cargo test -p galexy-core -p galexy-abi -p galexy-crypto -p galexy-galf -p gxld` |
| No secrets on serial | `cargo test -p runner --test audit_strings` |
| QEMU | `cargo test -p runner --test boot --release` |

Test kernels live in `crates/galexy-os/src/bin/test-*.rs`. The runner builds one BIOS image and one UEFI image per binary. A typing test drives the shell the way a person would and asserts on the serial log.

The release suite is 127 tests, `-smp 2`, one QEMU per CPU. `--test-threads=1` runs them one at a time when a failure is easier to read that way. Each boot gets its own serial log, data disk, and QMP socket. The boot disk is a snapshot. `galfs.img` in the repo root is not touched.

`GALEXY_ACCEL=tcg` forces the emulator. CI does that. KVM is used on a laptop where `KVM_CREATE_VCPU` works. `test-big` boots only under KVM. The rustc tests run when `target/galexy-rustc/rustc` existed at image build, and the python tests when `target/galexy-python/python` did. They skip cleanly when the ELF was absent.

## How it is reached

CI (`.github/workflows/ci.yml`) runs fmt, the host suites, clippy on the host crates, the kernel bins, and the userspace programs, then `audit_strings` and the full boot suite under TCG.

`scripts/review-smoke.sh` is the short loop: host suites plus a handful of boots, when you do not want to wait for all 127.

## Contract

* A behavior change in the kernel or the shell grows or updates a boot test in the same change.
* A new `test_*` seam in the kernel is listed in the DESIGN seam table. Those functions are how a test kernel pokes a clock or a token. The production image does not call them.
* Serial logs must not contain passwords. `audit_strings` is the ratchet.
* `cargo fmt --all -- --check` is not optional.

## What to change

Name the test after the contract, `something_test_passes` or `shell_something_typing_e2e`. Assert on a serial line you printed on purpose. Watchdog lines under TCG are slow-guest noise. A missing `hello from rustc on galexy` is a failure.

The toolchain is `nightly-2026-10-08`. Do not let `rustup` float.

## Related

[[Build]] · [[Conventions]] · [[Performance]] · [[Threats]]

Written from [`README.md`](https://github.com/linuts/galexy.os/blob/master/README.md) → Tests, and `.github/workflows/ci.yml`.
