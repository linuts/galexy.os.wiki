# rustc

The compiler on Galexy is upstream `rustc`, built once on the host with the Cranelift backend, and dropped on a ramdisk. Without `target/galexy-rustc/rustc` the shell prints `rustc: not in this image` and `scripts/build-galexy-rustc.sh`. `cargo run` boots `galexy-os-desk` when `target/galexy-rustc/rustc` or `target/galexy-python/python` was present at image build. That image carries the compiler, `gxld`, the target JSON, and `srlib/*`, and `python` when that ELF was built too. The shared test ramdisk stays the small userspace set. CI does not run `x.py`.

## Role

Type `rustc` at the prompt and get a real compile. The gate is one file:

```text
echo fn main(){println!("hello from rustc on galexy");} > hello.rs
rustc hello.rs -o /hello
/hello
```

`/hello` prints `hello from rustc on galexy`, and the prompt comes back.

## Code

| Piece | Where |
| --- | --- |
| How the ELF is built | `scripts/build-galexy-rustc.sh`, `scripts/galexy-rustc.patch` |
| Nightly | `nightly-2026-10-08` |
| Login image | `galexy-os-desk` on `cargo run` when the ELF exists. `galexy-os-rustc` is the compiler-only image the older boots still use. `--rustc` does not select a different image; it errors when the ELF is missing |
| What the compiler reads | `/x86_64-unknown-galexy.json` and `/lib/rustlib/x86_64-unknown-galexy/lib/` |

The sysroot path has no spec-hash suffix. There are 32 rlib and rmeta files, about 90 MiB. `core`'s `.rmeta` is about 66 MiB. That file lives in the RAM store, imported by `sched::install_compiler_sysroot` after `sched::init` and before the seats start. The serial line is `rustc-sysroot: 33 entries`. Images without `srlib/` return immediately. The copy is repeated every boot. It is not sealed to disk. See [[Sealed disk]].

The import lands in the admin tree. Another account does not see those libraries.

## How it is reached

`rustc` is a ramdisk label. The shell passes argv and waits. Because the name has no `/`, the child receives the query grant and the loader grant. Query is what makes `read_dir` see the sysroot. The loader is what lets rustc spawn `gxld`.

`-o hello` fails on the login image. `hello` is already the sample program, and the shell does not rewrite rustc's arguments. Use `-o /hello`.

A pipeline stage does not receive the loader, so `rustc` is the command itself, not the left side of a pipe.

Soft-float warnings from the target are expected. They are not `error:`.

The files snapshot is 8192 bytes. The login image's ramdisk names plus the sysroot paths fit. A tree full of extra files before rustc starts can push a library out of that list, and the compile then cannot find `std`.

Idle logout pauses while the shell waits on the compile, up to 15 minutes. See [[Login]].

## Contract

* `panic = abort`. A type error prints the diagnostic and exits. It does not unwind.
* The target JSON is not edited to change the linker. The compiler injects `gxld`.
* `cargo` on Galexy, proc macros, rebuilding rustc or std on the machine, and incremental compilation are out of scope.
* The hello compile fits the 128 MiB RAM pool and the 16 MiB path-spawn cap. Those ceilings stay.

## What to change

A compiler change is a host rebuild of the ELF plus a boot. `rustc_hello_typing_e2e` types the gate above. It skips when `target/galexy-rustc/rustc` was absent at image build. `rustc_print_cfg_typing_e2e` checks `target_os="galexy"`. `rustc_obj_matches_host` checks that `--emit=obj` matches the host Cranelift object.

## Tests

`rustc_image_login_typing_e2e`, `rustc_print_cfg_typing_e2e`, `rustc_hello_typing_e2e`, `rustc_hello_runs`, `rustc_obj_matches_host`.

## Related

[[Runtime]] · [[gxld]] · [[Shell]] · [[Build]] · [[Python]]

Written from [`docs/RUSTC.md`](https://github.com/linuts/galexy.os/blob/master/docs/RUSTC.md).
