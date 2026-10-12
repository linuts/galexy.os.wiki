# Capabilities

A capability is a 64-bit handle. The low 48 bits are an index. The top 16 are the rights snapshot taken when the handle was issued. Forging a word with the right index and the wrong generation fails.

## Role

Caps are how ring 3 touches anything the kernel owns: the console, the keyboard, a file, a pipe, a child process, the power switch, init's control channel.

Reserved indexes you will see in listings:

| Index | What it is |
| --- | --- |
| 1 | Console |
| 2 | Self |
| `0x8000` | Keyboard |
| `0x8001` | Loader |
| `0x8002`–`0x8007` | stats, tasks, threads, power, files, dmesg |
| `0x8008` | Init's control channel |

File caps start at 3. There are 64 of them. Process caps start at `0x80`. There are 16 of them. Those bands do not overlap.

## Code

`crates/galexy-abi` defines `Cap`, `CapRights`, and the reserved indexes. The kernel checks them in `crates/galexy-os/src/sched/syscalls.rs` before any work happens. Process-cap bookkeeping is `sched/spawn.rs`.

## How it is reached

Spawn returns a process Cap to the parent. `open` returns a file Cap. `pipe` returns two. `channel` returns a pair of endpoints. `give` moves a Cap to another live task and attenuates the rights. `close` drops it.

`read` on a query Cap (`stats`, `tasks`, `threads`, `files`, `dmesg`) returns text, one record per line. The field set grows. Parse it defensively.

## Contract

Rights you will actually see:

| Right | You may |
| --- | --- |
| READ / WRITE | Move bytes |
| EXEC | `spawn` through the loader Cap |
| POWER | `shutdown` / `reboot` |
| PROC_WAIT / PROC_KILL / PROC_TRANSFER / PROC_INSPECT | Wait, kill, `give`, or inspect that process |

SIGNAL and WAIT exist in the mask as reserved groundwork. Nothing uses them yet.

A Cap check is the kernel grant **and** the handle. Holding a loader index is not enough if the task's grants left the loader off. That is why a user ELF started from a galfs path cannot spawn: the shell never sets the loader grant on a path. See [[Shell]].

Debug ids in `tasks` are for humans and serial lines. There is no syscall that turns a debug id into a Cap.

## What to change

New handles append. Do not renumber. A new right bit needs `galexy-abi`, [[ABI]], the DESIGN syscall section, and the `galexy-rt` wrapper in one change. `spawn` is the experimental call. The others in the stability table are not.

Process caps and galfs tokens are different objects. A token is not a Cap. Both die with the task that holds them.

## Tests

`proccap_test_passes`, `procgive_test_passes`, `capforge_test_passes`, `selfcap_test_passes`.

## Related

[[Model]] · [[ABI]] · [[Syscalls]] · [[Loader]]

Written from [`docs/ABI.md`](https://github.com/linuts/galexy.os/blob/master/docs/ABI.md) and [`docs/PROCESS.md`](https://github.com/linuts/galexy.os/blob/master/docs/PROCESS.md).
