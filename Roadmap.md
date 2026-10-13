# Roadmap

Where the tree actually is, and the two gates that are still the owner's.

## Role

Stop a newcomer from inventing a socket API, or from re-doing the compiler, because an old paragraph still reads like a plan.

## Code

The scorecard is [`docs/ROADMAP.md`](https://github.com/linuts/galexy.os/blob/master/docs/ROADMAP.md). Checkboxes live in `TODO.md`. The changelog is one line per merged change, newest first.

## How it is reached

Milestones 1–61 and 63–96 are in the tree. Milestone 62, an on-OS compiler of our own, was superseded. The compiler is [[rustc]]. Python is [[Python]].

Phases 11, 12, and 14 are done. Galexy is a Rust target. `gxld` links. `std` has a platform layer. A normal `cargo run`, once the host ELFs exist, runs:

```text
rustc hello.rs -o /hello
/hello
python hello.py
python
```

`python` with no file is the REPL (`>>>`, `exit()`). The release suite is 127 tests under TCG, BIOS and UEFI, `q35` and `pc`. The rustc and python boots skip when those ELFs were absent at image build.

## Contract

Still open, on purpose:

| Gate | What it is waiting on |
| --- | --- |
| `review-rc1` | The owner tags it. The checklist under Milestone 52 is otherwise checked. |
| `v1.0` | Phase 10 (an address, a datagram, and a lane you can `fetch`), Phase 13 (a listed USB device and the driver table), a host where `KVM_CREATE_VCPU` succeeds, the KVM cells in [[Performance]], and the owner's tag. BIOS, UEFI, TCG, `q35`, and `pc` are already green. Phase 14 has landed. |
| Phase 10 | Network, before that tag. Milestones 78–85. DHCP or a fixed address, one datagram, then a granted TLS 1.3 lane. The plan is [[Network]]. Nothing in that phase is built yet. |
| Phase 13 | USB, after Phase 10 and before the tag. Milestones 86–88. See devices, and one driver table. Vendor drivers stay unwritten. The plan is [[USB]]. |
| Phase 14 | Done. RustPython at the login shell. Milestones 91–96. `python hello.py`, a file copy, and a REPL. No new syscall, no `pip`, no socket. `cargo run` carries it, and [[rustc]], when those ELFs were built. The page is [[Python]]. |
| Phase 15 | Sealed commits. Milestones 97–99. A dirty sync becomes one virtio request, then a commit of the changed bytes plus one metadata seal. The login table stays. It can land beside Phase 10 and Phase 13, and it does not gate `v1.0`. Checkboxes are in `TODO.md`. Nothing in that phase is built yet. |

There is no USB stack. The framebuffer stays where the bootloader mapped it. KPTI, IBRS, MDS, and CET stay waived. See [[Threats]].

## What to change

A new milestone is a section in `TODO.md` and a paragraph in `docs/ROADMAP.md` before the code, then the code, then the checkbox. This page gets a sentence when the phase closes. Do not tick a box for a behavior you have not seen in QEMU.

Standing habit from the roadmap: each change leaves the system bootable. Measure before you optimize. The modern device path comes first.

## Related

[[Home]] · [[Performance]] · [[Tests]] · [[rustc]] · [[Python]] · [[Network]]

Written from [`docs/ROADMAP.md`](https://github.com/linuts/galexy.os/blob/master/docs/ROADMAP.md).
