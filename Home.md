# Galexy.OS

Twelve consoles. Two CPUs. A shell that can compile Rust and run Python on a normal boot, once those programs have been built.

This is the developer manual. It walks the kernel, the login session, the disk, and the programs that run on top, in the same order every time. If you want to see the machine before you read the machinery, do the demo first. It takes a few minutes and it is the whole security story in one grant.

<p align="center">
  <img src="https://github.com/linuts/galexy.os/raw/master/docs/logo.png" alt="Galexy.OS" width="280">
</p>

## Try the demo

```sh
cargo run --release -- --display
```

A fresh `galfs.img` has no volume passphrase. tty1 asks you to choose one and confirm it, then to log in as `admin` / `admin` and run `passwd`. There is no passphrase to type until you choose it. Test kernels still unlock with `galfs` on their own.

Then: leave a file on Desktop, add `eve`, switch to F2, and hand her seat list and read on `/Desktop`. The steps, including the exact `grant` line, are on [[Demo]].

`python` and `rustc` are not in that image until you build them. The shell says `not in this image` and names `scripts/build-galexy-python.sh` or `scripts/build-galexy-rustc.sh`. The next `cargo run --release` then carries whichever ELF exists. See [[Python]] and [[rustc]].

Headless `cargo run --release` types in this terminal. F1–F12 need the window.

## What you are looking at

Galexy is a small capability-based operating system in Rust. It boots BIOS and UEFI, runs a ring-3 userland from a tar ramdisk, and keeps user files in a sealed filesystem called galfs.

You hold a capability, or you do not. A process Cap is how you wait for a program. A galfs token is how you read a file. A path is only a name. Login buys you a home tree. Everything else is a card someone handed you.

The kernel is `crates/galexy-os`. The shared ABI is `crates/galexy-abi`. The shell, init, and the other programs live under `crates/userspace`.

## How this manual is arranged

| You want to… | Start here |
| --- | --- |
| Boot it and click around | [[Demo]] · [[Build]] · [[First session]] |
| Learn the rules before the code | [[Model]] · [[Capabilities]] · [[ABI]] |
| Change the kernel | [[Kernel]] |
| Change a device | [[Drivers]] |
| Change login, the shell, or init | [[Session]] |
| Change files on disk | [[galfs]] · [[Sealed disk]] |
| Build a program, or run `rustc` | [[Runtime]] · [[gxld]] · [[rustc]] |
| Run a Python program | [[Python]] |
| Reach another machine | [[Network]] |
| See a plugged-in device | [[USB]] |
| Review a change | [[Threats]] · [[Tests]] · [[Conventions]] |

## Adding a page

The sidebar is the map. A new topic is one page, seven sections, and one sidebar line:

1. **Role** — what this part is for.
2. **Code** — crate and module.
3. **How it is reached** — who calls it, and what it calls next.
4. **Contract** — the invariants a caller can rely on.
5. **What to change** — the usual edit, and what has to move with it.
6. **Tests** — the boot or host test that fails if this breaks.
7. **Related** — the neighboring pages, and the repo file this page was written from.

Put the page under the group it belongs to ([[Kernel]], [[Drivers]], [[Session]], or the matching header in the sidebar). Keep the deep page to one topic. The group page stays the table of contents.

The repo files (`docs/DESIGN.md`, `docs/ABI.md`, `TODO.md`, and the rest) stay next to the code, so a contract change still lands in the same pull request. This wiki is the reading copy.

Status, October 2026: milestones 1–61 and 63–96 are in the tree. The open gates are the owner's `review-rc1` and `v1.0` tags. There is no network yet, and nothing on the USB bus is visible. Phase 10 (Milestones 78–85) gets an address and a lane. Phase 13 (Milestones 86–88) lists USB devices. Phase 14 has landed: `cargo run` carries `rustc` and `python` when those ELFs were built, and `python` with no file is the REPL. Phase 15 (Milestones 97–99) is the sealed-commit plan: one virtio request, then a commit of the changed bytes plus one metadata seal. It does not gate `v1.0`. `v1.0` waits on Phase 10, Phase 13, and a KVM pass. See [[Network]], [[USB]], [[Python]], [[rustc]], [[galfs]], and [[Roadmap]].
