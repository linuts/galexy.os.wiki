# Threats

Read this before you call a change "security". It names what the system actually defends, who it is defending against, and what it has deliberately left out.

## Role

Keep the review honest. A control that exists has a test. A waiver is written down. A gap is a gap.

## Code

The source of this page is [`docs/THREAT.md`](https://github.com/linuts/galexy.os/blob/master/docs/THREAT.md). `SECURITY.md` points there for scope. Mechanisms live on [[Memory]], [[Login]], [[Sealed disk]], and [[Loader]].

## How it is reached

Five adversaries are enough to steer a review:

| Who | The story | Where it stands |
| --- | --- | --- |
| Someone with the disk image | They want the files and the password hashes. | Defended. The slot is sealed. A wrong volume passphrase does not open it. |
| A user program | They want the kernel, or someone else's files. | Defended for a bare program and for a galfs ELF started with no arguments. Empty tokens, `validate_elf`, no loader on a path. |
| The other seat | They want your session. | Defended. A password buys your tree. Idle logout and lockout bound a live seat. |
| A ramdisk program the shell trusts | `rustc`, `nano`. | Accepted. The ramdisk is the operator's input. `rustc` receives the loader so it can run `gxld`. `nano` receives the keyboard. |
| A console flood | They want to hide the log. | Bounded. 512 bytes of console per tick. Not an isolation guarantee. |

## Contract

* Audit lines never contain a password, a volume passphrase, or a hash. `audit_strings` fails the suite if the word `password` appears on serial.
* KPTI, IBRS, MDS, and CET are waived for this single-tenant guest. The kernel half stays mapped. Do not "fix" that in a drive-by.
* User ASLR is absent on purpose. Every ELF links at the same base.
* There is no network, so there is no remote attacker in this model yet.
* There is no Python interpreter yet. When Phase 14 lands it, the program is ring 3 and holds the seat's tokens. It does not add a syscall or a socket. See [[Python]].

A galfs path with arguments inherits the caller's cards, because the user named that program, and it cannot spawn. That is [[Shell]].

## What to change

A new defense updates `docs/THREAT.md` with the test that fails if the defense regresses. A new waiver says why, in that file, not in a comment nobody will find. If you are about to weaken idle logout or hand the loader to a path program, this page is the argument you have to answer.

## Tests

`userfault`, `wx`, `smep`, `smap`, `umip`, `capforge`, `badelf`, `negative`, `idle`, `lockout`, `unlock`, `audit_strings`.

## Related

[[Login]] · [[Sealed disk]] · [[Loader]] · [[Conventions]]

Written from [`docs/THREAT.md`](https://github.com/linuts/galexy.os/blob/master/docs/THREAT.md).
