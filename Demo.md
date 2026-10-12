# Demo

A short path through login, a second account, an access card, and two consoles. This is the tour to give someone before they read [[Model]].

No command on this page prints a password. The terminal is the console. After you log in, `dmesg` shows the kernel lines, including the grant.

## Role

Prove the session with your hands. tty1 and tty2 are different logins. A path in another person's tree stays invisible until a card says otherwise.

## Do this

```sh
cargo run --release -- --display
```

Headless `cargo run --release` can type the login in this terminal. Steps that press F1 or F2 need the window. Those keys are PS/2. Quit a headless session with Ctrl-A, then X.

1. tty1 asks for a name and a masked password. Type `admin`, then `admin`. The password line shows stars.
2. The shell requires `passwd` before other commands. Enter a new password twice. The serial line is `[auth] passwd user=admin`. The secret stays off that line.
3. `useradd eve`, and set eve's password at the star prompt. The serial line is `[auth] useradd user=eve`.
4. Press **F2**. tty2 is a second login. Log in as `eve`. The prompt is `eve@galexy>`.
5. Press **F1**. Back on admin, run:

   ```text
   grant r /Desktop shell2
   ```

   That gives eve's seat read on admin's Desktop. The serial line names the actor, the path, the rights mask `0x1`, and the target `shell2`.
6. Press **F2**. Run `ls /admin@/Desktop`. The card is what makes that path visible. `dmesg` prints the recent kernel lines, including the grant.
7. Press **F1**. Run `revoke r /Desktop shell2`. The next `ls` on tty2 fails the token check.
8. `logout` on either seat returns to the login screen. The last logout seals the volume.

If the seat asks for a volume passphrase before `Login as:`, type `galfs`. That is the bring-up passphrase for a sealed `galfs.img`. Details are on [[Build]].

Ctrl-C cancels a password prompt. Ctrl-D is not end-of-file. Arrow up and down recall history on that seat only.

## What you just saw

* A password buys your own tree. It does not buy anyone else's.
* `grant` moves a card onto another live seat. `revoke` takes it back.
* F-keys are seats, not programs. Typing `shell` will be refused. See [[Init and seats]].
* The audit line names who did what. It never carries the password.

## Code

The script this page follows lives in the repo as [`docs/DEMO.md`](https://github.com/linuts/galexy.os/blob/master/docs/DEMO.md). The shell commands are implemented in `crates/userspace/shell`. The grant syscall lands in `crates/galexy-os/src/sched/galfs.rs`.

## Related

[[First session]] · [[Login]] · [[galfs]] · [[Quotas and shares]]
