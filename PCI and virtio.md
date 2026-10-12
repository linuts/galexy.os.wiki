# PCI and virtio

`-M q35` is the default machine. Configuration space is ECAM when ACPI offers an MCFG table. virtio devices speak 1.x and signal with MSI-X.

## Role

Find the keyboard and the disk without pretending the machine is a 1998 PC. Keep one fallback for each legacy path so a boot on `-M pc` still has a story.

## Code

`drivers/pci.rs`, `drivers/virtio_pci.rs`, `drivers/virtio_blk.rs`, `drivers/virtio_input.rs`. Discovery uses ACPI from [[CPU and interrupts]].

## How it is reached

Boot walks PCI, claims virtio-blk and virtio-input, and programs MSI-X. If virtio-input is missing, PS/2 is the keyboard. If virtio-blk is missing, galfs uses the ATA primary slave. Port-based PCI configuration and the legacy virtio I/O BAR still exist for the old machine. They are not the path `cargo run` takes.

## Contract

* The modern path is the one new code extends.
* Each legacy device keeps a name and a single regression boot: PS/2 typing, PIO IDE on `-M pc`, the legacy virtio BAR, port PCI config.
* QEMU TCG does not enumerate x2APIC or TSC-deadline. That is a firmware limit, not a missing driver. The LAPIC timer still fires.

There is no network device yet. virtio-net is Phase 10, after the `v1.0` tag. See [[Roadmap]].

## What to change

A new virtio device gets a driver under `drivers/`, a claim in the PCI walk, and a wake path into `sched/`. It does not get a busy-wait. Look at virtio-blk before you copy an older spin loop from a blog.

## Tests

`shell_ps2_typing_e2e` for the fallback keyboard. The galfs disk tests cover virtio-blk. `test-dmasplit` covers both transports.

## Related

[[Drivers]] · [[Block devices]] · [[Keyboard]] · [[Boot]]

Written from [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md) and [`docs/ROADMAP.md`](https://github.com/linuts/galexy.os/blob/master/docs/ROADMAP.md) → Phase 9.
