# USB

A plugged-in device should show up as a row you can read. This phase does that, and it locks the only place a driver is allowed to live. It does not drive the device yet.

Nothing here is built. The milestones come after [[Network]] and before the `v1.0` tag. The virtual NIC does not wait on them. `virtio-net` is PCI.

## Role

See what is on the bus, and make the next driver a checklist instead of a new design.

A keyboard, a stick, or a USB Ethernet dongle has nowhere to attach today. Input is virtio-input, with PS/2 as the fallback. Disks are virtio-blk. Phase 13 adds an xHCI controller and a list. Vendor drivers stay unwritten until someone numbers a milestone for one row.

## Code

The plan is [`docs/USB.md`](https://github.com/linuts/galexy.os/blob/master/docs/USB.md). The inventory is [`docs/DEVICES.md`](https://github.com/linuts/galexy.os/blob/master/docs/DEVICES.md). Checkboxes are Milestones 86–88 in `TODO.md`.

```text
xHCI
    │  transfer rings
    ▼
controller Cap     only the usb service
    │
    ▼
usb                ring 3, child of init
    │
    └── list       any logged-in seat
```

The controller is Cap `0x800B`. The list is Cap `0x800C`, one opcode, `list`. The kernel moves the rings. The service reads descriptors. A bad length is an error, and the rest of the bus stays up.

## How it is reached

Milestone 86 brings the controller up under QEMU's `qemu-xhci`. Milestone 87 starts the `usb` service, the same kind of init child as `net` ([[Services]]). The runner attaches one USB device with a known vendor and product. `list` prints the bus address, the IDs, the class, and a short string.

A USB keyboard that shows up in that list does not type. The keys you already have stay virtio-input and PS/2 until a later milestone says otherwise.

Milestone 88 is the driver table. It ships with no vendor module in it. A device with no row is listed and left alone. A test can add a row, watch the module run, and delete the row and watch the module stop. That is the gate.

The inventory has one shape for every device, USB or PCI:

| Column | What it holds |
| --- | --- |
| Kind | `usb` or `pci` |
| ID | vendor and product, or a class |
| Linux index | the path of an open driver that already claims those IDs |
| Contract | the public spec or datasheet our code is written from |
| Module | where the Rust lives, or `unwritten` |
| Milestone | the number allowed to create it |
| Status | `planned`, `unwritten`, or `landed` |

The Linux path is an index. It tells us the device exists and which IDs it uses. Those drivers are GPL, and this tree is MIT, so the file is not copied, translated, or linked. The Galexy module is written from the contract column.

virtio-net is a row in that table, owned by [[Network]]. A future NIC that is not virtio delivers Ethernet frames to `net`. It does not grow a second TCP stack. The example rows for an Intel Ethernet controller and for USB CDC-NCM are `unwritten` on purpose. They show the shape. They are not permission to start.

## Contract

* One controller, 32 devices, 8 interfaces each, a 4096-byte configuration descriptor, 64-byte strings. Past a budget, enumeration returns an error.
* DMA is one descriptor per physically contiguous run, the same rule as the block device and the wire.
* Only the `usb` service holds the controller. Any logged-in seat may list. A logged-out task may not.
* `MAX_PROC_CAPS` stays 16. `usb` is one more long-running child of init.
* Adding a driver is the checklist in the plan: a row, one module, one line in the driver table, a test where a different ID is listed and not claimed. There is no second registration path.

## What to change

86 is the controller. 87 is the list. 88 is the empty table and the inventory. A vendor driver waits until 88 has landed and a new milestone number is written next to its row.

A network change still follows [[Network]]. A device change edits `DEVICES.md` in the same commit as the module. Status `landed` moves when the box is checked, not when the file is created.

## Tests

None of these boot yet. When they do: the controller comes up, a known QEMU device appears in `list`, a hostile descriptor length does not take down the bus, and a driver that is not in the table is not called.

## Related

[[Network]] · [[Roadmap]] · [[Services]] · [[Drivers]] · [[Threats]]

Written from [`docs/USB.md`](https://github.com/linuts/galexy.os/blob/master/docs/USB.md) and [`docs/DEVICES.md`](https://github.com/linuts/galexy.os/blob/master/docs/DEVICES.md).
