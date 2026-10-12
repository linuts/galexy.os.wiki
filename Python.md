# Python

A login seat should be able to run a Python program before `v1.0`. The interpreter is upstream RustPython. The command is `python`. Nothing here is built.

This phase can land beside [[Network]] and [[USB]]. It does not wait on a lane, and it does not add a socket.

## Role

Run one `.py` file with the seat's own tokens, then return to the prompt.

```text
echo 'print("hello from python on galexy")' > hello.py
python hello.py
```

A second program reads a galfs file and writes another. That is the gate.

## Code

The plan is [`docs/PYTHON.md`](https://github.com/linuts/galexy.os/blob/master/docs/PYTHON.md). Checkboxes are Milestones 91–96 in `TODO.md`.

The ELF is built on the host, the way [[rustc]] is, and it stays off the shared ramdisk. `cargo run --release -- --python` boots `galexy-os-python` once the ELF exists. A normal `cargo run` does not carry it.

The pin will live in `scripts/rustpython.rev`. The frozen module list will live in `scripts/python-allow.txt`. Neither file exists yet.

## How it is reached

`python hello.py` is a ramdisk program with arguments. The shell already passes argv and waits. Init does not start the interpreter, and there is no new syscall and no new capability.

The program holds the seat's galfs tokens. A path the seat cannot read is a Python exception. The interpreter does not become admin because it is the interpreter, and it does not spawn a child.

## Contract

* The language runtime is RustPython. CPython does not enter the tree. The checkout stays on the host, with its own license notices.
* The stdlib is an allow-list. `builtins`, `sys`, and `io` are the start. Anything else that is frozen has a line in the list. Any other import is `ImportError`, and the process stays up.
* `pip`, a REPL, `subprocess`, `os.fork`, `ctypes`, and `socket` are not on that list. `std::net` stays unsupported. A later milestone that wants a peer uses a lane ([[Network]]).
* `time.monotonic` follows `Clock`. `time.time` follows `Date`, and it raises when the date is unset. It does not report uptime as a wall clock.
* Guest RAM stays 2 GiB, `DISK_VERSION` stays 12, and the target JSON stays as it is, unless Milestone 93 writes a new budget after a boot shows the fault.

## What to change

91 pins the commit and links the ELF. 92 freezes the allow-list. 93 prints the hello line in a test kernel. 94 reads and writes a file. 95 builds the login image. 96 types the hello line at a real prompt. That last boot is the gate.

A new module is a line in the allow-list in the same change. A socket-shaped API is still refused.

## Tests

None of these boot yet. When they do: `bin/test-python` prints the hello line, a missing token is an exception rather than a kernel panic, and `python_hello_typing_e2e` types `python hello.py` on the Python image. The typing test skips when the ELF was absent at image build.

## Related

[[rustc]] · [[Runtime]] · [[Roadmap]] · [[galfs]] · [[Network]]

Written from [`docs/PYTHON.md`](https://github.com/linuts/galexy.os/blob/master/docs/PYTHON.md).
