# Drivers

Devices sit behind a small Rust API. `arch/` programs the controller. The driver moves bytes. `sched/` is who gets woken up.

The default machine is QEMU `-M q35`: PCIe, virtio 1.x, a framebuffer the bootloader already mapped. Older paths still exist, each with one regression boot, and they are named on the page that owns them.

## The map

| Page | Device |
| --- | --- |
| [[Screen]] | Pixel framebuffer, twelve consoles, the status row |
| [[Keyboard]] | virtio-input, PS/2 as the fallback |
| [[Serial and dmesg]] | COM1, and the ring you read with `dmesg` |
| [[Block devices]] | `BlockDevice`, virtio-blk, ATA |
| [[PCI and virtio]] | ECAM, virtio 1.x, MSI-X, and the legacy fallbacks |

## How a driver should behave

* Complete the interrupt by waking a parked thread. Do not spin for a million iterations.
* Do not call another driver. Share a trait (`BlockDevice`) or a wake callback in `sched/`.
* Stay on the modern path. If you touch a legacy device, keep it as the fallback and leave its one test green.
* DMA stays inside the buffer you were given. A virtio descriptor per physically contiguous run is the rule that kept a sector from walking off the end of a frame. See [[Block devices]].

## Adding a driver page

One device, the seven sections from [[Home]], a row in the table above, and a sidebar line under **Drivers**.

## Related

[[Kernel]] · [[PCI and virtio]] · [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md)
