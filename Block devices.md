# Block devices

galfs does not know about PCI. It knows `BlockDevice`: read sectors, write sectors, flush. virtio-blk is the device you get from `cargo run`. ATA is the named fallback.

## Role

Move sealed GALF slots on and off a disk, and complete the I/O by waking the thread that asked, not by spinning.

## Code

| Piece | Module |
| --- | --- |
| The trait | `drivers/block.rs` |
| virtio-blk | `drivers/virtio_blk.rs` |
| ATA primary slave | `drivers/ata.rs` |
| Who the filesystem calls | `sched/galfs.rs` |

`cargo run` attaches `galfs.img` as virtio-blk-pci. `GALEXY_GALFS_IDE=1` attaches it as the IDE slave instead. The boot image itself stays on a snapshot disk. The data image is the persistent one.

## How it is reached

A galfs sync writes the inactive slot, checksums it, flushes, and publishes the new generation. The flush has to reach the device. virtio completion parks the caller on `IO_BLOCK` and wakes it from the interrupt (or the next timer tick if the interrupt line was missed). ATA PIO is the legacy path and stays that way.

## Contract

* DMA descriptors cover one physically contiguous run. A sector that straddles two frames becomes two descriptors. `DISK_BUF` is page-aligned. This is the bug where a transfer walked into the next physical frame and faulted inside the page tables.
* Capacity is queried from the device. A short disk does not get a second, invented geometry.
* If both sealed slots fail their checks, galfs stays unavailable. Sync returns an error. The kernel does not format over them.
* virtio-blk is preferred when it is present.

## What to change

A new transport implements `BlockDevice` and a flush that actually waits. Add it next to virtio-blk. Do not teach `galfs.rs` about PCI. The durability story is on [[Sealed disk]].

## Tests

`ata_absent_returns_unsupported`, `galfs_disk_*`, `test-dmasplit`, `blocks_test_passes`. Persistence is covered for virtio-blk and for IDE with `cache=writethrough`, `writeback`, and `none`.

## Related

[[Drivers]] · [[Sealed disk]] · [[PCI and virtio]]

Written from [`docs/GALFS.md`](https://github.com/linuts/galexy.os/blob/master/docs/GALFS.md) → Storage stack, and [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md) → block.
