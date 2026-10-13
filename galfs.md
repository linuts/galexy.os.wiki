# galfs

galfs is the user filesystem. An actor is an account. An object is a file or a directory. A token is the card that lets a task touch that object. A path is only how you point at it.

## Role

Store each account's tree, and make every read and write show the card it used.

## Code

`crates/galexy-os/src/sched/galfs.rs` is the live table. The on-disk format shared with the host is `crates/galexy-galf`. Host `fsck` is `galfs-fsck`. The long version is [`docs/GALFS.md`](https://github.com/linuts/galexy.os/blob/master/docs/GALFS.md).

## How it is reached

Login sets `fs_root` to your actor's root and installs `RIGHT_ALL` on it. Paths without an owner walk from that root. `/eve@Desktop/notes` resolves the actor `eve`, then walks from her root. You still need a token. Admin's own card does not cover eve's tree. `su eve` installs `RIGHT_ALL` on her root for that seat.

The shell composes absolute paths. `cd` never reaches the kernel. Components are ASCII letters, digits, `.`, `_`, and `-`. `.` and `..` are `BadValue`. Depth is at most 8. A trailing slash marks a directory.

Ramdisk names are checked first for a bare `open`. A path that contains `/` skips the ramdisk. That is why `/hello` can exist beside the sample program `hello`. See [[Loader]].

## Contract

| Right | Bit | You may |
| --- | --- | --- |
| READ | `0x1` | Read bytes |
| WRITE | `0x2` | Write bytes |
| LIST | `0x4` | List children |
| CREATE | `0x8` | Create a child |
| REMOVE | `0x10` | Remove a child |
| ONCE | `0x80` | One-shot, `grant` / `su` only |

A token on an ancestor covers descendants. `grant` can only give rights the caller already holds. `revoke` clears one exact card.

`read` and `write` share a cursor. `seek` moves it (`SET`, `CUR`, `END`). `write` past the 32 KiB on-disk file promotes that file into the RAM store (80 MiB per file, 128 MiB pool). Those bytes are not sealed into the v12 disk. [[Sealed disk]] is what reboot keeps. Phase 15 (Milestones 97–99, in `TODO.md`) is the plan for a commit that writes the changed bytes plus one metadata seal. It is not built yet.

`stat` needs LIST and fills a 48-byte record. Opening a directory is `Unsupported`. Listing is the files snapshot, one 8192-byte buffer.

## What to change

A new file operation is a syscall that takes a path or a Cap, checks a token, and updates the table under the lock order in [[Sync]]. Then it syncs, or it documents why it does not. Do not add a permission bit that is "the caller's uid". There isn't one.

## Tests

`galfs` coverage in `test-galfs`, `paths_test_passes`, `ops_test_passes`, `open_test_passes`, `cards_test_passes`, `indirect` coverage for the on-disk tree.

## Related

[[Sealed disk]] · [[Quotas and shares]] · [[Login]] · [[Model]]

Written from [`docs/GALFS.md`](https://github.com/linuts/galexy.os/blob/master/docs/GALFS.md).
