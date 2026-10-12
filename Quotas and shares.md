# Quotas and shares

Your home is yours. A card is how someone else sees a piece of it. A quota is how big that home is allowed to get.

## Role

Keep one account from filling the table, and make sharing either a live card (`grant`) or a durable one (`share`) that comes back at the next login.

## Code

Quotas and the share records live in `sched/galfs.rs`, in the same sealed slot as the files. The shell commands are `quota`, `grant`, `revoke`, `share`, `unshare`, `tokens`, and `su`.

## How it is reached

`useradd eve` creates an actor and an empty `Desktop`. New users get the default object count and byte count. Admin sits at the table maximum. `quota` prints the 16-byte record: objects used, objects max, bytes used, bytes max. Growing past either limit is `NoResource`.

`grant r /Desktop shell2` is the demo. It resolves `/Desktop` with the caller's tokens, checks the caller holds read, and pushes that card onto the live task named `shell2`. `revoke r /Desktop shell2` removes that exact card. The serial line records actor, path, rights, and target.

`share` writes a durable record. The next login of that account receives the card again. `unshare` removes the record. `grant` is gone when the target task exits. `share` is not.

`su eve` is the big hammer: the seat's tokens become `RIGHT_ALL` on eve. It is not a stack of previous cards. Come back with `su admin` if the seat was born admin.

## Contract

* `grant` cannot mint rights. You hand over a subset of what you hold, on that object or an ancestor.
* `useradd` and `userdel` require the caller's root to be `admin`. `userdel` refuses `admin`, refuses an actor a live task still uses, and refuses an actor that still has open caps.
* `userdel` also clears tokens and durable shares that named that actor's objects.
* Paths do not grant rights. `/eve@/` parses. The token check still happens.

## What to change

A new right bit is an ABI change. See [[ABI]]. A new share shape belongs in the sealed actor record, which means a `DISK_VERSION` bump. See [[Sealed disk]].

## Tests

`quota_test_passes`, `shares` coverage, `share_disk_persists_across_reboot`, `cards_test_passes`, and the [[Demo]] itself (`shell` typing tests around grant).

## Related

[[galfs]] · [[Demo]] · [[Login]] · [[Model]]

Written from [`docs/GALFS.md`](https://github.com/linuts/galexy.os/blob/master/docs/GALFS.md) and [`docs/AUTH.md`](https://github.com/linuts/galexy.os/blob/master/docs/AUTH.md).
