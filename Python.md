# Python

A login seat runs a Python program. The interpreter is upstream RustPython. The command is `python`. Phase 14 (Milestones 91–96) has landed.

`cargo run` builds `target/galexy-python/python` when it is missing, and the same for `rustc`, then boots that image. No flag selects it. `GALEXY_SKIP_COMPILERS=1` skips the build, and the shell prints `python: not in this image` and `scripts/build-galexy-python.sh`. `python` with no file is the REPL. `cargo test` does not build the ELF.

## Role

Run one `.py` file with the seat's own tokens, then return to the prompt. With no file, read the keyboard.

```text
echo 'print("hello from python on galexy")' > hello.py
python hello.py
```

The line prints, and the prompt comes back. A second program reads a galfs file and writes another.

`python` alone prints `galexy python` and a `>>> ` prompt. `exit` or `exit()` returns to the shell. Ctrl-D on an empty line does the same. A line that ends with `:` or that still has an open bracket or quote continues on `... `.

`python` and `rustc` are ramdisk programs. `ls` at `/` lists them. `help` does not: that menu is the shell builtins and the named helpers. A bare name the shell does not know loads from the ramdisk.

## Code

The contract is [`docs/PYTHON.md`](https://github.com/linuts/galexy.os/blob/master/docs/PYTHON.md). Checkboxes are Milestones 91–96 in `TODO.md`.

| Piece | Where |
| --- | --- |
| Pin | `scripts/rustpython.rev` (`85d5956dbbc17b359b103f9988276589b126a08a`) |
| Patch | `scripts/galexy-rustpython.patch` |
| Allow-list | `scripts/python-allow.txt` |
| Host build | `scripts/build-galexy-python.sh` |
| ELF | `target/galexy-python/python` (not committed) |
| Image | `galexy-os-desk`, what `cargo run` boots when this ELF or the compiler ELF exists |

The ELF is built on the host, the way [[rustc]] is. The shared test ramdisk stays without it, so CI does not fetch RustPython. When both ELFs exist, one desk image carries `python` and the compiler sysroot. `--python` still parses and only errors when the ELF is missing. It does not pick a different image.

`open` and `io.open` are the same function, `_io.open`. `import io` is the `_io` module, because the frozen tree has no separate `io.py`. A text open is a `TextIOWrapper` over a buffered reader or writer over `_io.FileIO`. `FileIO` reads and writes bytes through `std::fs`. There is no file descriptor, so `fileno` and `opener` raise, and `closefd=False` raises. A missing token is `OSError`. Text mode is UTF-8. `close`, including the end of a `with`, flushes. An unreferenced file is collected at the end of the statement, and that collection flushes it too.

## How it is reached

`python hello.py` is a ramdisk program with arguments. The shell passes argv and Cap-waits. Init does not start the interpreter. There is no new syscall and no new capability.

Bare `python` is the same program with an empty argument blob, plus the keyboard grant. The shell waits. Keyboard reads do not echo; the REPL echoes each character itself. Without that grant a keyboard read looks like end of file and the REPL returns at once.

The program holds the seat's galfs tokens. A path the seat cannot read is `OSError`. The interpreter does not become admin because it is the interpreter, and it does not spawn a child.

The leader stack is 4 pages. `main` allocates a 17 MiB heap buffer and runs the interpreter there. Guest RAM stays 2 GiB.

## Contract

* The language runtime is RustPython. CPython does not enter the tree. The checkout stays on the host, with its own license notices. The pin is MIT.
* The stdlib is an allow-list. `builtins`, `sys`, and `io` start the list. Anything else that is frozen has a line in the list. Any other import is `ImportError`, and the run exits non-zero. The kernel stays up.
* `pip`, `venv`, `subprocess`, `os.fork`, `ctypes`, `sqlite3`, and `socket` are not on that list. `std::net` stays unsupported. A later milestone that wants a peer uses a lane ([[Network]]).
* `time.monotonic` follows `Clock` (milliseconds since boot, as seconds). `time.time` follows `Date`, and it raises `OSError` (`civil date is unset`) when the date is unset. It does not report uptime as a wall clock.
* Guest RAM stays 2 GiB, `DISK_VERSION` stays 12, `Lane` stays 35, and the target JSON stays as it is.
* Hash seeding mixes `Clock`. This guest's `RDRAND` does not return bytes under QEMU TCG. The mix is not a secret.

## What to change

A new module is a line in `scripts/python-allow.txt` in the same change. A socket-shaped API is still refused. A stack or heap budget that changes is written in `docs/PYTHON.md` first.

The host build checks out the pin and applies the patch only when `crates/galexy-python` is missing from that checkout. A local edit of `main.rs` survives a rebuild only while that crate is already there. The patch has to contain the program you mean to ship.

## Tests

`bin/test-python` (`python_hello_runs`) prints the hello line, rejects `import socket`, reads and writes a galfs file, and checks `Date` and `Clock`. A missing token is `OSError` and a non-zero exit, not a kernel panic. A guard-page fault exits 0, so the boot also rejects `[pf]`.

`python_repl_typing_e2e` types the REPL on `galexy-os-python`. `python_hello_typing_e2e` types `python hello.py` and a file copy on `galexy-os-desk`, the image `cargo run` boots. Both skip when the ELF was absent at image build.

## Related

[[rustc]] · [[Runtime]] · [[Shell]] · [[Roadmap]] · [[galfs]] · [[Network]]

Written from [`docs/PYTHON.md`](https://github.com/linuts/galexy.os/blob/master/docs/PYTHON.md).
