# Sealed disk

A stolen `galfs.img` should be noise. The live table in RAM is what the kernel edits. The disk holds two sealed copies, and a crash is allowed to lose the one that was mid-write.

## Role

Durability for the actor table, the object table, and the password hashes, with a volume key that leaves RAM on the last logout.

## Code

`sched/galfs.rs` (`DISK_VERSION` is 12). The host codec is `crates/galexy-galf`. Each slot is 288 sectors: a wrapped volume key, then a ChaCha20-HMAC payload of actors, objects, shares, the bitmap, and the blocks. GALF v12 stores the PBKDF2 iteration count on the actor. Older images, including v11, are refused. Delete `galfs.img` or let a fresh format replace them. There is no silent migrate.

## How it is reached

Format creates a random volume key. The operator's passphrase derives a KEK with PBKDF2 and wraps that key. A production disk has no passphrase until the first login chooses one. Test kernels wrap with `galfs`. File bytes never hit the disk in the clear.

A sync writes the inactive slot at generation + 1, with a CRC and an AEAD tag, then flushes. The previous slot stays valid if the machine dies mid-write. The newest slot that passes the checks wins. If both slots wear the GALF magic and both fail, galfs refuses to format and stays unavailable.

Production boot does not auto-unlock. An empty image asks the operator to choose a passphrase and confirm it. A sealed image asks for the one already on the disk. `volpass` re-wraps the key. Test kernels unlock with `galfs` themselves. A wrong passphrase keeps the RAM table and will not sync to disk.

The last logout and `power` zero the volume key. Cold-boot RAM is accepted as a leftover. The kernel does not promise to scrub DRAM.

Large files in the RAM store (see [[galfs]]) are not part of this slot. Past 32 KiB, file bytes live in RAM. `core`'s metadata is about 66 MiB, so the compiler sysroot is imported into that RAM store on every rustc boot and is gone at power-off. See [[rustc]].

Host v13 can seal a larger image. `check_image` accepts it. The kernel still loads and syncs v12 only. Phase 15 (Milestones 97–99) is the plan to change that: one virtio request for the current slot, then a commit of the changed blocks plus one metadata seal. The login table stays. Nothing in that phase is built yet.

## Contract

* Magic is `GALF`. The version is bound into the AEAD associated data, so a slot from another version does not open.
* Commit order is write inactive, then checksum, then flush, then publish the generation.
* `sync` from the shell is an explicit barrier. Ordinary creates and writes also publish a slot.
* The crash window is about a second of unflushed edits, plus whatever happened after the last successful sync.

## What to change

A format change bumps `DISK_VERSION` in the kernel and in `galexy-galf` together, refuses the old image with a serial line, and updates [[Build]]'s "delete `galfs.img`" note. Do not migrate in place.

## Tests

`galfs_disk_recovers_*`, `galfs_disk_refuses_format_when_both_slots_corrupt`, `crash_injection_picks_consistent_slot`, `unlock_test_passes`, `passwd_on_sealed_disk_typing_e2e`, `reviewer_demo_typing_e2e`, `galexy_galf` slot tests.

## Related

[[galfs]] · [[Block devices]] · [[Login]] · [[Threats]]

Written from [`docs/GALFS.md`](https://github.com/linuts/galexy.os/blob/master/docs/GALFS.md) → Sealed slots.
