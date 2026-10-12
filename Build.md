# Build

Get a window, a serial console, and a disk. Then come back to [[Demo]].

## Role

The runner turns the kernel into a BIOS or UEFI image and boots it under QEMU. You work from the repo root of [linuts/galexy.os](https://github.com/linuts/galexy.os).

## What you need

Linux, QEMU, and the Rust nightly pinned in `rust-toolchain.toml` (`nightly-2026-10-08`). UEFI needs an OVMF firmware image.

```sh
# Arch example
sudo pacman -S --needed qemu-desktop ovmf
```

`rustup` installs the pinned toolchain on the first `cargo` command. Add `rustfmt` and `clippy` when you want the same checks CI runs.

## Boot it

```sh
cargo run --release                   # BIOS, headless; type in this terminal
cargo run --release -- --display      # also open the framebuffer window
cargo run --release -- --uefi         # UEFI — set OVMF_FD if the default path is missing
```

When `target/galexy-rustc/rustc` or `target/galexy-python/python` was present at image build, that same `cargo run` boots `galexy-os-desk`. Both ELFs means one image: `rustc` with its sysroot, and `python`. No flag selects it. `--rustc` and `--python` still parse and only error when that ELF is missing. The one-time host builds are `scripts/build-galexy-rustc.sh` and `scripts/build-galexy-python.sh`. CI does not run them. See [[rustc]] and [[Python]].

`--display` is the one you want for the demo. F1–F12 are PS/2 keys. They have no UART equivalent, so a headless session cannot switch seats.

Headless mode shares the terminal with the QEMU monitor. Ctrl-A does not reach the shell there. Ctrl-A, then X, quits QEMU. The window's keyboard still sends Ctrl-A to the guest.

Default firmware for UEFI in the suite is `OVMF_FD=/usr/share/ovmf/OVMF.fd`. Distro paths vary. `/usr/share/ovmf/x64/OVMF.4m.fd` is another common one.

KVM is used when a vCPU can actually be created. Set `GALEXY_ACCEL=tcg` to force the software emulator. On a host where `KVM_CREATE_VCPU` fails, leave the override on `tcg`. Forcing `kvm` there fails the run immediately.

## The disk

`cargo run --release` creates `galfs.img` in the repo root and attaches it as virtio-blk on `-M q35`. The file is gitignored. A brand-new image has no volume passphrase. The shell asks you to choose one and confirm it, then to log in as `admin` / `admin` and run `passwd`. A later boot asks `Volume passphrase:` for the one you chose. Test kernels still unlock with `galfs` on their own. Host `galfs-fsck` defaults to that same string; pass `--passphrase` for a disk you chose.

```sh
GALEXY_GALFS_IMG=/path/to/img cargo run --release
GALEXY_GALFS_IDE=1 cargo run --release    # attach as the IDE slave instead
```

If a boot refuses the disk after a format change (`[galfs] disk corrupt; refusing silent format`), delete `galfs.img` and boot again. The kernel will not silently reformat a volume it can see but cannot parse.

The guest prefers virtio-blk when that device is present, and the ATA primary slave otherwise. The keyboard prefers virtio-input. PS/2 is the fallback when that device is absent.

## Code

| Piece | Where |
| --- | --- |
| Images and QEMU | `crates/runner` |
| Kernel | `crates/galexy-os` |
| Toolchain pin | `rust-toolchain.toml` |
| Focused smoke | `scripts/review-smoke.sh` |

`cargo build -p runner` builds every image under `target/`. The boot disk is a private snapshot. `galfs.img` is the persistent one.

## Tests

Host suites and the QEMU suite are on [[Tests]]. A full release boot is:

```sh
cargo test -p runner --test boot --release
```

## Related

[[Demo]] · [[First session]] · [[rustc]] · [[Python]] · [`README.md`](https://github.com/linuts/galexy.os/blob/master/README.md)
