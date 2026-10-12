# CPU and interrupts

Two CPUs, one kernel, and a rule: an interrupt handler does the minimum and gets out. The scheduler and the syscall path do the thinking at a safer time.

## Role

Bring up the application processors, route hardware interrupts, and keep the TLB honest when one CPU changes a page table the other is using.

## Code

| Piece | Module |
| --- | --- |
| Per-CPU identity, AP startup | `arch/cpu.rs` |
| IDT | `arch/idt.rs` |
| Local APIC, one-shot timer | `arch/apic.rs` |
| I/O APIC | `arch/ioapic.rs` |
| ACPI (MADT, FADT, HPET) | `arch/acpi.rs` |
| TLB shootdown | `arch/mm/shootdown.rs` |
| Legacy 8259 | `arch/pics.rs` — masked when the FADT says the pair is absent |

## How it is reached

Boot parses ACPI, programs the I/O APIC, and starts the second CPU. Each CPU has its own LAPIC timer. The timer is one-shot: a quantum while the CPU is busy (`online()` milliseconds, so 2 ms with both CPUs up), or a stretch toward the next whole second when the CPU is idle so the status bar can move.

A page-table edit that another CPU might be using goes through `shootdown_others`. Heap growth in the kernel is the everyday case. The shootdown IPI is vector `0xF8`.

Keyboard, virtio, and the timer all land in drivers or `arch/` and then wake a parked thread. They do not take the locks those threads hold. [[Sync]] is the list.

## Contract

* x2APIC and TSC-deadline are used when CPUID says they exist. QEMU TCG through 8.2 does not enumerate either. The LAPIC path still works.
* SMEP, SMAP, and UMIP turn on when CPUID reports them. User copies go through `arch/user_copy.rs`, which brackets the access with `stac` / `clac` when SMAP is on.
* KASLR slides dynamic kernel mappings inside P4 indexes 1 through 24.
* KPTI, IBRS, MDS, and CET are waived for this single-tenant guest. The kernel half stays mapped. [[Threats]] records that on purpose.
* A CPU that still has runnable threads and has not entered the scheduler for about two seconds prints one `[watchdog]` line. That line is a clue, not by itself a failed boot. Under TCG it can show up while the guest is simply slow.

## What to change

New interrupt sources get a vector, an I/O APIC route, and a wake path. Do not block in the handler. If you need a lock that a syscall also takes, read [[Sync]] before you write the handler.

The 8259, the PIT, and port-based PCI config stay as named fallbacks. The modern path is the default. [[PCI and virtio]] is that path.

## Tests

`smp_test_passes`, `ipi_test_passes`, `smpstress_test_passes`, `apic_test_passes`, `acpi_test_passes`, `smep_test_passes`, `smap_test_passes`, `umip_test_passes`, `kaslr` coverage in `test-kaslr`.

## Related

[[Kernel]] · [[Scheduling]] · [[Sync]] · [[Memory]]

Written from [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md) and [`docs/SCHEDULING.md`](https://github.com/linuts/galexy.os/blob/master/docs/SCHEDULING.md).
