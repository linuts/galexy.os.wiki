# Keyboard

Keys arrive from virtio-input when that device exists, and from the PS/2 controller when it does not. The seat that is on screen is the seat that receives them.

## Role

Decode scan codes into characters, queue them for the visible console, and park a `read` on the keyboard Cap until a character exists.

## Code

`drivers/keyboard.rs` and `drivers/virtio_input.rs`. The keyboard Cap is index `0x8000`. A blocking read parks in `sched/iowait.rs` and wakes from the interrupt.

F1–F12 are PS/2 keys. They select the visible console. They do not arrive over the serial line, which is why [[Demo]] needs `--display` for the second seat.

## How it is reached

The shell reads the keyboard Cap one character at a time and edits the line locally. `nano` is the program that receives the keyboard grant so it can read keys while the shell Cap-waits. Other programs do not get that grant. See [[Shell]].

Every key delivered to a TTY stamps `last_input_tick` on the user threads of that TTY. The idle lock measures from there. See [[Login]].

## Contract

* The queue drops the newest key on overflow and counts the drop. It does not drop the oldest and pretend nothing happened.
* A paste that does not fit at the password prompt is refused. The prompt keeps showing stars. The secret is not echoed.
* Ctrl-C on a logged-in seat interrupts the foreground job. Ctrl-C at a password prompt cancels the prompt.
* The keyboard stays a single consumer on the BSP, next to the framebuffer.

## What to change

A new modifier or a new special key is a decoder change plus a typing test. Do not poll. Park the reader. If virtio-input is absent, PS/2 has to keep working. `shell_ps2_typing_e2e` is that fallback.

## Tests

`shell_ps2_typing_e2e`, `shell_password_paste_typing_e2e`, `audit_console_test_passes`, `idle_test_passes`.

## Related

[[Drivers]] · [[Screen]] · [[Login]] · [[PCI and virtio]]

Written from [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md) → keyboard.
