# Performance

The bar is "does not fall over", measured. Desktop throughput is not the goal. A number in a comment is not a measurement.

## Role

Record what a release boot actually costs under TCG, and the ceilings a future KVM run has to stay under.

## Code

`crates/galexy-os/src/bin/test-bench.rs` prints `[bench] name=<id> us=<n>`. The table you cite is [`docs/PERF.md`](https://github.com/linuts/galexy.os/blob/master/docs/PERF.md).

## How it is reached

```sh
GALEXY_ACCEL=tcg cargo test -p runner --test boot --release -- --exact bench_test_passes
```

The guest TSC is calibrated over a short halt against `timer_ticks`. The landing host has no KVM column: `KVM_CREATE_VCPU` faults, and the runner refuses `-accel kvm` there instead of hanging on an empty serial log. On a host where the probe succeeds, the same test fills the KVM cells. The ceilings in `docs/PERF.md` are loose upper bounds until that happens.

Yield under TCG is about 2.2 ms per call. That cost is the emulator leaving the guest for a syscall. A debug build on the same host landed within a few percent, so it is not "we forgot `-O3`".

## Contract

Fixed capacities you will hit while writing code:

| What | Ceiling |
| --- | --- |
| Live threads | 64 |
| Open files | 64 |
| Process caps | 16 |
| Spawn argument | 4096 bytes |
| Shell line | 80 bytes |
| User heap | 1 GiB |
| Spawned stack | 17 MiB (default 16 pages) |
| RAM-store file | 80 MiB, 128 MiB pool |
| Console | 512 bytes per tick |
| Sleep | 1 ms through 60 s |

PCID is waived. A CR3 switch is a full TLB flush, and the yield bench does not even switch CR3. A new kernel heap allocator is waived for the same reason: the numbers that hurt are elsewhere.

## What to change

A performance change cites a `docs/PERF.md` number from before and after. If you do not have a KVM host, say the TCG number and do not invent the other column. Do not tighten a frozen scheduler constant to chase a bench. [[Scheduling]] owns those.

## Tests

`bench_test_passes`. The runner enforces the KVM ceilings only when it actually booted with KVM.

## Related

[[Scheduling]] · [[Memory]] · [[Tests]] · [[Roadmap]]

Written from [`docs/PERF.md`](https://github.com/linuts/galexy.os/blob/master/docs/PERF.md).
