# First session

You are logged in. The prompt looks like `admin@galexy>`. This page is the short map of that seat. The mechanisms behind it start at [[Session]].

## What the screen is doing

After `passwd`, a small dashboard prints: OS, TTY, user, uptime, heap, galfs, tasks. `fetch` prints it again. The bottom row is a live strip (uptime, heap, galfs, tasks, frames). Text scrolls above that row.

The prompt's left side is the account. The right side of the story is the seat: F1 is tty1, and the shell there is named `shell`. F2's shell is named `shell2`. That name is what `grant` targets.

## Keys

| Key | What it does |
| --- | --- |
| F1–F12 | Switch consoles. Each seat has its own login. |
| ↑ / ↓ | Command history. Logout writes it to `shell.history`. |
| ← / → · Ctrl-A · Ctrl-E · Ctrl-U | Move in the line, jump to the ends, clear it. |
| Ctrl-C | Cancel a prompt, or kill the foreground job. |

Ctrl-D does nothing. It is not end-of-file here.

## Commands you will actually type

| Command | What it does |
| --- | --- |
| `help` | The command list. |
| `ls` / `echo hi` / `mkdir box` / `cat` / `nano` | Files in your tree. In `nano`, Ctrl-O saves and Ctrl-X leaves. |
| `cp` / `mv` / `rm` / `stat` / `truncate` | Copy, rename, remove, look, resize. |
| `echo hi \| cat` | One pipeline. |
| `echo *` | One `*` in a word, expanded in the current directory. |
| `whoami` / `users` / `useradd` / `passwd` / `volpass` | Accounts, and the volume passphrase. `volpass` is admin, after `passwd`. |
| `quota` / `tokens` | Your limits, and the cards you hold. |
| `grant` / `revoke` / `share` / `unshare` / `su` | Cards. Walk them on [[Demo]]. |
| `stats` / `tasks` / `threads` / `dmesg` / `sync` | Queries and the kernel log. These need a login. |
| `echo $?` | Exit status of the last program the shell waited for. |
| `hello` / `linger` / `nap` | Sample programs from the ramdisk. |
| `svc status shell` | Whether that one service is running. Any login. `start`, `stop`, and `restart` are admin. The names are on [[Services]]. |
| `shutdown` / `reboot` | Ask init to power off or reset. Admin only. |
| `logout` | Back to the login screen. |

Typing `shell` is refused. Seats are F-keys.

A line with a space runs a program and waits. `hello` alone starts the sample program and gives you the prompt back while it runs. On a normal `cargo run`, once the host ELFs were built, `rustc hello.rs -o /hello` is the compiler and `python hello.py` runs a file. `python` with no file is the REPL (`>>>`, `exit()`). The compiler output has to be `/hello`. The bare name `hello` is already the sample program. `help` does not list `rustc` or `python`; `ls` does, because they are ramdisk programs. See [[rustc]] and [[Python]].

## Code

The line editor and builtins are `crates/userspace/shell`. The kernel still owns the keyboard, the framebuffer, and the syscall behind each command.

## Related

[[Demo]] · [[Login]] · [[Shell]] · [[Jobs]] · [[Services]]
