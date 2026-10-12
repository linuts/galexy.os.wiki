# Memory

Four layers, and they are not interchangeable. Physical frames. Kernel virtual memory. A per-task user address space. A heap the task asks for with `map`.

## Role

Give the kernel a heap, give each program its own pages, and make a bad pointer from ring 3 into an error instead of a write into somebody else's memory.

## Code

| Layer | Module |
| --- | --- |
| Frame bitmap | `arch/mm/mod.rs` |
| Page tables | `arch/mm/paging.rs` |
| Kernel heap | `arch/mm/heap.rs` |
| TLB shootdown | `arch/mm/shootdown.rs` |
| User copies | `arch/user_copy.rs` |
| User heap syscall | `sched/syscalls.rs` (`map`) |
| Large galfs files in RAM | `sched/large.rs` |

The frame bitmap covers 4 GiB. QEMU is started with 2 GiB. `physical_memory_offset` is `0x0000_4000_0000_0000`.

## How it is reached

Boot maps the physical window, then the kernel heap (it grows in 64 KiB chunks). Each user task gets its own page tables, cloned from a fresh kernel half. The program is mapped at `USER_IMAGE_BASE` (`0x0000_0C80_0000_0000`). `PT_LOAD`s have to fall inside the following 512 MiB.

`map` grows that task's heap, starting 512 MiB above the image base. The budget is `USER_HEAP_PAGES` (262_144 pages, 1 GiB). The leader's stack stays small (4 pages). A thread it spawns defaults to 16 pages and may ask for up to 4352 pages (17 MiB), which is the compiler's number. See [[rustc]].

W^X is enforced on user mappings. A segment that wants write and execute is refused before it is mapped. Guard pages sit at the edges that have them. The kernel stack has a canary, checked when the thread is reaped.

## Contract

* Every user pointer is walked before the copy. A hole is `BadBuffer`.
* SMAP, when the CPU has it, stays on around those copies.
* Kernel allocations do not happen on the interrupt-flag-off syscall path. If you need a buffer there, it was allocated earlier.
* There is no PCID. A CR3 switch flushes the TLB. That cost is accepted. [[Performance]] says why.
* The framebuffer stays where the bootloader mapped it. `BootInfo` does not hand over a physical framebuffer address, so the kernel does not remap it.

## What to change

A new user mapping goes through the paging module, with W^X in mind, and a shootdown if another CPU might still hold the old translation. A new big buffer in the kernel is a heap allocation with a bound. Unbounded `alloc` in a syscall is how a guest program becomes a denial of service.

galfs files past the on-disk cap promote into the RAM store in `sched/large.rs`: 4 KiB blocks, 80 MiB per file, 128 MiB shared. That store is not the sealed disk. [[Sealed disk]] says what actually survives a reboot.

## Tests

`memory_test_passes`, `paging_test_passes`, `heap_test_passes`, `heapgrow_test_passes`, `freshl4_test_passes`, `userfault_test_passes`, `wx_test_passes`, `userheap_test_passes`.

## Related

[[Kernel]] · [[Loader]] · [[CPU and interrupts]] · [[Sync]]

Written from [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md) → Memory policy.
