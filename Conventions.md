# Conventions

The rules a change has to follow so the next person can review it. The binding copy is [`docs/STYLE.md`](https://github.com/linuts/galexy.os/blob/master/docs/STYLE.md). This page is the short form.

## Role

Keep the kernel reviewable. Most of these exist because a specific bug already happened.

## Code

`crates/galexy-os` is `no_std`. Public kernel items have doc comments. Inline comments are for the thing a reader cannot see: a hardware quirk, a `SAFETY` invariant. `.unwrap()` does not belong on a path that can fail. Return a `Result`. Panic is for "continuing would corrupt the machine".

`galexy-core` stays allocation-free and platform-free. Crypto lives in `galexy-crypto` or core, not in `arch/`.

## How it is reached

`main.rs` wires modules. Only `arch/` touches ports. Drivers do not call drivers. Cross-module calls go through the public functions of the module that owns the data.

The syscall path with interrupts off does not allocate and does not take a lock a timer also needs. [[Sync]] is the order. Every user pointer is walked first. [[Syscalls]] is that rule.

## Contract

* No new `static mut`.
* Secrets live in stack buffers and are wiped on every path, including the error path. Comparison is constant-time. Nothing secret is logged.
* A GALF layout change bumps the version and refuses the old image. It does not migrate in place. Commit order stays: write the inactive slot, checksum, flush, publish.
* An ABI change updates `galexy-abi`, `docs/ABI.md`, DESIGN, and the userspace wrapper together. [[ABI]] lists what is stable.
* The modern device path is the one you extend. A legacy device keeps its name and its one regression test. [[PCI and virtio]] lists them.
* `spawn` stays experimental until a milestone says otherwise.

## What to change

Docs move with the code: the module comment, the `TODO.md` box when a milestone closes, `README.md` if a person at the prompt can see the change, and the deep doc (`docs/AUTH.md` and the rest). This wiki is the reading copy of those files. Update the repo file in the same pull request, then bring the page over.

`cargo fmt --all` before you push. Clippy is `-D warnings`, the three invocations in `.github/workflows/ci.yml`.

## Tests

The suite on [[Tests]] is the enforcement. `audit_strings` is the one that catches a logged secret.

## Related

[[Tests]] · [[Sync]] · [[ABI]] · [[Threats]]

Written from [`docs/STYLE.md`](https://github.com/linuts/galexy.os/blob/master/docs/STYLE.md).
