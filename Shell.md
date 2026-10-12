# Shell

The shell is a ring-3 program that reads keys and calls `spawn`. It is not a kernel subsystem with a special backdoor. When it wants a file, it uses the same syscalls you do.

## Role

Turn one line into a builtin or a program, and decide which grants that program receives.

## Code

`crates/userspace/shell`. Builtins and the spawn fallback are `src/builtins.rs`. Pipelines are `src/jobs.rs`. The line is 80 bytes (`LINE_MAX`). The kernel's argument blob is 4096 bytes. The line is the tighter limit.

## How it is reached

A line with no space and no builtin is `launch`. The name is a ramdisk label or, if it contains `/`, a galfs path. The shell rewrites `./hello` from the login directory `/` into `/hello`, because galfs rejects `.` and `..`. The program starts with empty tokens, no loader, and the prompt returns when the load finishes. `hello` and `linger` keep running after that.

`help` lists builtins and the named helpers (`ls`, `cat`, `echo`, `nano`, and the rest). `python` and `rustc` are ramdisk programs, so `ls` shows them and `help` does not. A bare name the shell does not know loads from the ramdisk.

A line with a space that is not `echo`, `ls`, `nano`, or another named utility falls through to the program spawn. The shell splits the rest into a NUL-separated argv, sets `SPAWN_INHERIT` and the query grant, and Cap-waits.

The loader bit is set only when that program name has no `/`. `rustc hello.rs -o /hello` is a ramdisk label, so rustc can spawn `gxld`. `/hello` with arguments inherits the session and cannot spawn. Echo, ls, and the other named utilities return earlier and do not get the loader either.

The shell does not rewrite the program's own arguments. `-o hello` is the bare name `hello`, which is the sample program, so create fails with `Unsupported`. The login compile uses `-o /hello`.

`nano` also gets the keyboard grant. The shell Cap-waits, so it is not reading that seat's keys at the same time. Bare `python` gets that same grant, because that is the REPL, and the shell waits until `exit()`. `python hello.py` does not take the keyboard. See [[Python]].

A pipeline (`echo hi | cat`) is a different path. Stages get the query grant and the pipe caps. They do not get the loader. `rustc` has to be the command itself.

A trailing `&` (`cmd &`) sets `SPAWN_NO_FG` and does not wait, so idle logout still applies at the prompt. `jobs` lists those Caps and `fg` waits on one. See [[Jobs]].

`svc`, `shutdown`, and `reboot` `send` on the init Cap and print the reply. `svc status shell` is the status of one named row. The table is on [[Services]].

## Contract

* Pre-login, the kernel refuses the spawn even if a grant bit is set. No `fs_root` means `AccessDenied`.
* `cd` stays inside the shell. The kernel always sees the absolute path the shell composed. `getcwd` on Galexy is `/` at login.
* `*` expands to one directory level, one star per word.
* `echo $?` is the exit status of the last Cap-wait.

## What to change

A new builtin that only needs the shell's own Caps can stay in `builtins.rs`. A new program belongs on the ramdisk and in the spawn policy above. If it must spawn children, it needs a reason to be a ramdisk label with arguments. A galfs ELF does not get the loader.

Do not raise `LINE_MAX` to fit a longer rustc command. The gate command already fits. A longer source is `nano`.

## Tests

`shell_run_hello_typing_e2e`, `shell_pipeline_glob_typing_e2e`, `shell_echo_status_typing_e2e`, `shell_nested_spawn_refused_e2e`, `shell_nano_typing_e2e`, `rustc_hello_typing_e2e`, `python_repl_typing_e2e`, `python_hello_typing_e2e`.

## Related

[[Session]] · [[First session]] · [[Loader]] · [[Jobs]] · [[Services]] · [[rustc]] · [[Python]]

Written from `crates/userspace/shell/src/builtins.rs` and [`docs/AUTH.md`](https://github.com/linuts/galexy.os/blob/master/docs/AUTH.md) → Spawn policy.
