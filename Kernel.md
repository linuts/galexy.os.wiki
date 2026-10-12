# Kernel

The kernel is one freestanding Rust binary, `crates/galexy-os`, built for `x86_64-unknown-none`. `main.rs` wires the pieces together. It is not where behavior lives.

Read [[Model]] first if you have not. Then pick the subsystem you are about to touch.

## The map

| Page | What lives there |
| --- | --- |
| [[Boot]] | Firmware, `BootInfo`, the order `kernel_main` brings the machine up |
| [[CPU and interrupts]] | IDT, LAPIC, I/O APIC, ACPI, the two CPUs, TLB shootdown |
| [[Memory]] | Frames, page tables, the kernel heap, user address spaces, the user heap |
| [[Scheduling]] | Who runs, who sleeps, who gets stolen onto the idle CPU |
| [[Syscalls]] | The gate from ring 3, and the promise that a bad argument is an error |
| [[Loader]] | Ramdisk ELF and galfs ELF, checked before any page is mapped |
| [[Sync]] | Which lock you may take while you already hold another |
| [[Drivers]] | Screen, keyboard, disk, PCI |

## How a change should feel

`arch/` is the only code that touches ports and registers. Drivers do not call each other. `sched/` owns tasks, spawn, galfs, and the syscall policy. A new syscall is a row in [[ABI]] and a function behind the table in `sched/syscalls.rs`.

User programs are not part of this crate. They link against `galexy-abi` and boot from the ramdisk. See [[Runtime]].

## Adding a kernel page

One topic, the seven sections from [[Home]], a row in the table above, and a sidebar line under **Kernel**. If the change is a device, it belongs under [[Drivers]] instead.

## Related

[[Boot]] · [[Conventions]] · [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md)
