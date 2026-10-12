# Screen

A pixel framebuffer, a bitmap font, and twelve cell grids. One of them is on the glass. The others remember what you typed.

## Role

Show text. The kernel log, the login prompt, and the shell all end up here. The last row belongs to the status bar. Everything else scrolls.

## Code

`drivers/screen.rs`. The bootloader maps a 1280×720 BGR framebuffer in QEMU. Glyphs come from `noto-sans-mono-bitmap` at 16 px. There is no VGA text mode.

The visible console's cursor, color, and CSI parser sit behind one mutex. Each of the twelve seats also keeps its own character grid behind that lock. F1–F12 chooses which grid is painted. The keyboard interrupt only records the index. The main loop paints.

## How it is reached

`out_char`, `out_str`, `clear_screen`, `set_color`, and `backspace` are the surface. Foreground color changes. The background stays black. Tab stops are every 8 columns.

A console write is committed only up to a byte that is not inside an escape sequence, so a budget slice cannot cut a cursor command in half and leave the next kernel line looking like garbage.

COM1 mirrors the visible console. The other seats stay on the glass only. See [[Serial and dmesg]].

## Contract

* The status row is not part of the scrolling region.
* A task may paint at most 512 bytes of console per tick. The rest waits. One tight loop cannot erase the other seats.
* The framebuffer is used where the bootloader mapped it.

## What to change

New visual state belongs in the per-seat grid, not in a second global. If you add a CSI sequence, finish the parser before you move the cursor, and add a case to the screen test. The shell's line editor assumes backspace and newline do what a terminal does.

## Tests

`screen` coverage in `test-screen`, `shell_command_center_typing_e2e`, `pathological_test_passes` for the byte budget.

## Related

[[Drivers]] · [[Keyboard]] · [[First session]]

Written from [`docs/DESIGN.md`](https://github.com/linuts/galexy.os/blob/master/docs/DESIGN.md) → screen.
