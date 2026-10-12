# Boot

From power to a logged-out login prompt. After this, the interesting code is [[Scheduling]] and [[Init and seats]].

## Role

The bootloader (crate v0.11, driven by `crates/runner`) turns the kernel ELF into a BIOS image and a UEFI image. It jumps to `kernel_main` with a `BootInfo`: memory map, framebuffer, RSDP, ramdisk.

The physical-memory window is fixed at `0x0000_4000_0000_0000`. ACPI tables, the LAPIC, and frame access all depend on that window being the whole of physical memory from the first instruction that needs it.

## Code

`crates/galexy-os/src/main.rs` is the sequence. `crates/runner` builds `galexy-os-bios.img` and `galexy-os-uefi.img` and is what `cargo run` actually execs.

## How it is reached

```text
BIOS or UEFI
  -> bootloader
       -> kernel_main(BootInfo)
            -> screen, arch, memory, interrupts
            -> sched::init
            -> galfs::init
            -> init and the twelve shells
```

On a boot whose ramdisk contains `srlib/` (`galexy-os-desk` and `galexy-os-rustc`), the sysroot import happens after `sched::init` and before the demo programs. Images without `srlib/` skip it. See [[rustc]].

`galfs::init` loads the newest valid GALF v12 slot when a disk is present and auto-unlock is on. Production boot leaves a usable disk locked. An empty image waits until the seat chooses a passphrase. A disk with GALF magic that fails the checks stays unmounted. The kernel will not paper over that with a new filesystem. See [[Sealed disk]].

## Contract

* BIOS and UEFI share the same kernel and the same syscall surface.
* The guest SMP shape is two CPUs. See [[CPU and interrupts]].
* Seats boot logged out. Nobody is `admin` until a password succeeds. See [[Login]].
* QEMU is `-M q35`, `-smp 2`, and 2 GiB of RAM for a normal run.

## What to change

A new boot step belongs in `main.rs` only as a call. The work belongs in the module that owns it (`arch::`, `drivers::`, `sched::`). If the step needs a page table, the frame allocator is already up. If it needs a task, `sched::init` has already run. Do not reach backward.

## Tests

`main_kernel_boots_and_timer_ticks` and `uefi_image_boots_and_timer_ticks` are the liveness pair. `cargo run --release` is the thing you stare at. See [[Build]].

## Related

[[Kernel]] · [[Memory]] · [[Init and seats]]

Written from [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md) → Boot flow.
