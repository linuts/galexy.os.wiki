# Scheduling

Round-robin on two CPUs. A thread runs, or it is parked, or it is gone. There is no priority and no affinity syscall. The policy is frozen so a "small" scheduler tweak does not quietly change every boot test.

## Role

Decide which slot runs on which CPU, and how a thread waits for a child, a key, a pipe, or a timer without spinning.

## Code

| Piece | Module |
| --- | --- |
| Thread table, states | `sched/thread.rs` |
| Park, wake, the timer scan | `sched/iowait.rs` |
| Spawn and the idle lock scan | `sched/spawn.rs` |
| LAPIC quantum | `arch/apic.rs` |

Slots are indexes into `THREADS`. A finished slot becomes a tombstone and is reused. The table is not compacted. The cap is 64 live slots.

## How it is reached

Spawn pins the new thread on the next online CPU. That CPU's rotation is round-robin among runnable slots it owns. The idle CPU may steal a thread, then leave it alone for 100 ticks. A busy CPU does not push work away.

The timer interrupt is the preemption point. While the CPU has work, it re-arms a quantum of `online()` milliseconds. While it is idle, it arms up to one second so the status bar and the idle-logout scan still run.

Park covers sleep, keyboard read, pipe read and write, virtio-blk completion, futex wait, and waiting for a child. The wake path is the only thing that makes the slot runnable again. `sleep` takes a millisecond count and clamps it to `1..=60_000`.

## Contract

| Rule | Value |
| --- | --- |
| Dispatch | Round-robin on the owning CPU. The kernel main loop is slot 0. |
| Placement | Pin at spawn, round-robin over online CPUs. |
| Migration | Idle-pass steal only. |
| Quantum | `online()` ms |
| Idle arm | At most 1000 ms |
| Sleep | `Syscall::Sleep`, stable |
| Priorities | None |

Idle lock is a scan over logged-in shells, not a separate timer. Five minutes without a key at the prompt freezes the seat (`[auth] idle lock`). The actor and the tokens stay. The password opens the same shell. Init does not respawn it. A shell that is Cap-waiting on a foreground child pauses that clock until the child exits, or until 15 minutes pass with no keys. Keys during `nano` move the window. A child that already inherited cards keeps them until that child exits. See [[Login]].

`Interrupted` is the error when a kill cancels a sleep, a keyboard read, or a pipe wait. The killed task's waiters see exit status 137.

## What to change

A frozen number in the table above is a milestone, or an explicit note in `docs/DESIGN.md`. Do not tweak `STEAL_COOLDOWN_TICKS` because a test got faster.

New wait reasons should park. A `yield` loop in a driver or a shell utility will show up as a hot CPU and a flaky test. Virtio-blk used to spin. It parks on `IO_BLOCK` now.

## Tests

`preempt_test_passes`, `smp_test_passes`, `fairness_test_passes`, `sleep_test_passes`, `idle_test_passes`, `userpreempt_test_passes`, `futex` coverage in `test-futex`.

## Related

[[Kernel]] · [[CPU and interrupts]] · [[Login]] · [[Jobs]]

Written from [`docs/SCHEDULING.md`](https://github.com/linuts/galexy.os/blob/master/docs/SCHEDULING.md).
