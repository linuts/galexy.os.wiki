# Network

A program holds a **lane**, or it holds nothing. A lane is one encrypted session to one peer. You can read it and write it. When you drop it, the session ends.

There is no socket on Galexy, and this phase will not add one. Nothing here is built yet. The milestones are the work, and they come before the `v1.0` tag.

## Role

Let a seat reach a peer on purpose, with a grant and a pinned key, while the kernel stays out of the protocols.

Today a packet has nowhere to arrive. That was a comfortable review property. It is also a machine you cannot use for the thing networks are for. Phase 10 closes that gap without importing a port table, a file-descriptor namespace, or a menu of socket options.

## Code

The plan is [`docs/NET.md`](https://github.com/linuts/galexy.os/blob/master/docs/NET.md). Checkboxes are Milestones 78–85 in `TODO.md`.

```text
virtio-net
    │  frames only
    ▼
wire Cap          only the net service
    │
    ▼
net               ring 3, child of init
    │  DHCP or a fixed address, ARP, TCP, TLS 1.3
    │  the record /net in the admin tree
    ├── lane      the program that was granted the name
    └── gate      the one listener for that name
```

The wire is reserved Cap `0x8009`. Seats talk to `net` on `0x800A`, the same kind of stamped message init already uses. The one new syscall is `lane`, number 34, and only the task named `net` may call it. `read` and `write` are the plaintext. Ordinary programs never pass an address or a port.

## How it is reached

`net` is a service init starts, the same shape as [[Services]]. It is the only task that sees frames. Before it can dial anyone it has to have an address of its own. Milestone 78 reads the MAC from the virtio-net device. Milestone 80 asks the wire with DHCP, or uses a fixed locator stored in a file. On QEMU's user network the answer is `10.0.2.15`, gateway `10.0.2.2`. ARP finds the gateway's MAC. Then `net` sends one UDP datagram, payload `galexy`, and the host has to receive it. TCP comes after that, in Milestone 81. A lane is later still.

The file is `/net` in the admin tree. It is a versioned record, parsed by one crate, not a pile of text files. Init creates an empty one (mode `ask`, no names) and hands `net` a card for that file only. `allow` and `grant` rewrite it, so a restart keeps the directory. The sealed-disk version does not change. There is no `/etc`.

Inside the record, a **name** (`echo`, `docs`) points at a locator and a 32-byte public key. A locator is the service's private note about where the peer sits. A program dials the name.

An admin installs the name and grants it to an actor. `fetch docs` is the shell command the phase is aiming at: dial, read to the end, print, prompt. A seat without the grant gets `access denied`, and the peer sees no handshake.

TLS is 1.3, with a maintained Rust implementation linked into `net`, not a handshake written for this tree. The key is the one the admin pinned. There is no public certificate bundle in the image. TLS 1.2, cleartext application bytes, compression, renegotiation, and 0-RTT are out of this phase. QUIC, later, would be another way to carry the same lane, not a second API.

`std::net` stays unsupported. A lane is not a `TcpStream`.

## Contract

* The kernel moves Ethernet frames and does not parse IP. DMA is bounded the way the block device already is: one descriptor per physically contiguous run.
* 32 lanes, 16 KiB each direction, 8 gates, a fixed pool of packet buffers. A peer that opens handshakes and never finishes them does not get to grow those numbers, and it does not get to stop `svc status shell` from answering.
* Session keys stay off the serial log, `dmesg`, and the console. An audit line carries a short fingerprint.
* `MAX_PROC_CAPS` stays 16. `net` is one long-running child of init, and it spends one of the slots left after the twelve seats.
* IPv4 and IPv6 are both locators inside `net`. The QEMU test uses user networking, which is IPv4. Programs do not choose a stack.
* USB networking, Wi-Fi, a second NIC, and a firewall language are not this phase. Seeing USB devices is [[USB]], after these milestones.

## What to change

Implement the milestones in order. 78 is the device and the MAC. 79 is the service that drops frames. 80 is the address and one datagram the host receives. 81 is TCP. 82 is the lane. 83 is names and gates, stored in `/net`. 84 is `fetch` typed at the login shell. 85 is the flood.

Do not start by adding `socket` "until the lane exists." The reserved indexes and syscall 34 are already written down in [`docs/ABI.md`](https://github.com/linuts/galexy.os/blob/master/docs/ABI.md) so they are not spent on something else.

## Tests

None of these boot yet. When they do: `bin/test-wire` for the device and the DMA split, a host that receives the UDP payload `galexy`, host tests for the record and the handshake, a typed `fetch`, and a flood that leaves the shell answering. The boxes in `TODO.md` stay open until a run shows the behavior.

## Related

[[Roadmap]] · [[Services]] · [[USB]] · [[ABI]] · [[Threats]] · [[Init and seats]]

Written from [`docs/NET.md`](https://github.com/linuts/galexy.os/blob/master/docs/NET.md).
