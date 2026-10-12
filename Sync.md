# Sync

The kernel is preemptible and it has two CPUs. The locks have an order so a timer and a syscall cannot wait for each other.

## Role

Make the lock story boring. If you are about to take a second lock, this page is the one you check.

## Code

`crates/galexy-os/src/sync.rs` is the mutex. Its relax path services TLB-shootdown IPIs, so a CPU spinning on a lock can still answer a shootdown. That closed a real deadlock: a lock holder took a page fault, the heap grew, and the other CPU was spinning with interrupts off waiting for the same lock, so the shootdown ack never arrived.

The written order lives in [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md) → Lock order. Read that table before you invent a new edge.

## How it is reached

Syscall code that runs with interrupts off does not allocate, and it does not take a lock that a timer or an IPI handler also needs. The main loop is the place that drains spawn, reaps threads, and commits galfs. Those paths turn interrupts off themselves around the critical section. They do not expect the caller to have done it.

`THREADS` and the galfs `TABLE` are the two locks people nest wrong. The grant path takes `THREADS`, then the table. Do not take them the other way. Password hashing runs before either lock. See [[Login]].

## Contract

* No new `static mut`. Use the mutex, an atomic, or per-CPU data.
* Interrupt handlers do not take `THREADS`.
* A shootdown must make progress even if the target CPU is inside `Mutex::lock`.
* Console, keyboard, and the framebuffer stay on the BSP. They are single-consumer. Idle steal does not move the interactive shell off that CPU.

## What to change

If a new lock joins the order, add it to the DESIGN table in the same change and say who already holds what when you acquire it. A test that used to pass and now wedges at `passwd` or during heap growth is this page until proved otherwise. `test-lockgrow` and `passwd_on_sealed_disk_typing_e2e` are the regressions that already exist for that shape.

## Tests

`lockgrow_test_passes`, `passwd_on_sealed_disk_typing_e2e`, `smpstress_test_passes`, `treechurn_test_passes`.

## Related

[[Kernel]] · [[CPU and interrupts]] · [[Memory]] · [[Scheduling]]

Written from [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md) → Lock order.
