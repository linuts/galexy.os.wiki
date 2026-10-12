# Jobs

The foreground job is the program Ctrl-C kills. The shell hears about it through a process Cap, not through a pid.

## Role

Track the one pipeline or program the seat is waiting on, and let a background program keep running after the prompt returns.

## Code

`crates/userspace/shell/src/jobs.rs` holds the pipeline and the job table. The kernel side is the per-tty foreground slot in `sched/spawn.rs` (`SPAWN_NO_FG` skips it) and `interrupt_foreground` for Ctrl-C.

## How it is reached

A normal command Cap-waits. The child is the tty's foreground. Ctrl-C kills that Cap's task and the shell comes back. `echo $?` prints the status.

`SPAWN_WAIT` still exists as a convenience that parks inside `spawn` itself. The shell does not use it. The shell uses `SPAWN_INHERIT` plus `wait` on the process Cap, so the Cap stays in the shell's table where Ctrl-C and `jobs` can see it.

A background command sets `SPAWN_NO_FG`. Ctrl-C does not target it. The shell records the Cap and returns to the prompt. `jobs` lists those Caps. `fg` waits on one. If the job table is full, the shell waits anyway and tells you.

Pipelines are up to a handful of stages, each with a process Cap, wired with `pipe` and `give`. The shell closes the ends it kept. The last stage's status is `$?`.

A bare `hello` drops its Cap on purpose. It is not a job you can `fg`. It runs until it exits, and the name stays busy (`NoResource`) if you try to start a second one.

## Contract

* Ctrl-C at the password prompt cancels the prompt. It does not kill init.
* Killing a parked read, sleep, or pipe wait returns `Interrupted` to that task. Waiters of a killed task see status 137.
* Idle lock freezes the seat. It does not exit the shell. A foreground wait pauses that for up to 15 minutes. A background job does not pause it, because the shell is back at the prompt. See [[Login]].

## What to change

New job control should keep holding process Caps. Do not record debug ids and try to turn them back into handles. There is no syscall for that. See [[Capabilities]].

## Tests

`jobcap` coverage in `test-jobcap`, `proccap_test_passes`, `shell_echo_status_typing_e2e`, `shell_pipeline_glob_typing_e2e`.

## Related

[[Session]] · [[Shell]] · [[Init and seats]] · [[Scheduling]]

Written from [`docs/PROCESS.md`](https://github.com/linuts/galexy.os/blob/master/docs/PROCESS.md) → Sessions and jobs.
