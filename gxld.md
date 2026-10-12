# gxld

`gxld` is the static linker. It reads relocatable ELF and archive members, and it writes the non-PIE executable the loader knows how to map. The kernel does not link anything.

## Role

Be the one linker for Galexy programs: the userspace tools, and the output of on-OS `rustc`.

## Code

`crates/gxld` is `no_std` plus `alloc`, on top of the `object` crate. The CLI speaks a GNU-ld-shaped command line because that is what `rustc` emits. `linker-flavor` is `gnu`. The target JSON still names `rust-lld` as its built-in default. The Galexy compiler injects `-Clinker=gxld` after the spec loads, so the JSON file stays untouched. Its hash is part of the compiler's crate identity.

## How it is reached

On the host, `gxld` links `hello`, `init`, `shell`, and the rest. The `galexy-os-gxld` image is those same programs re-linked with `-Clinker=gxld`, and it runs the same typing tests as the `rust-lld` image.

On Galexy, `rustc` spawns `gxld` from the ramdisk with the inherited session and the query grant. The link line is an `@` response file, because the argument blob and the shell line are happier with one filename than with a hundred libraries. `gxld` writes the output with `std::fs`. See [[Runtime]].

`.rlib` archives are pulled member by member. `lib.rmeta` is skipped. Strong undefined symbols pull. Weak ones do not. Duplicate strong definitions are an error that names the object. TLS relocations (`TPOFF32`, `TPOFF64`, `GOTTPOFF`) are in range. `.eh_frame` is not linked. Panic is abort, so there is nothing to unwind.

## Contract

* Output is a static executable at `USER_IMAGE_BASE`, `--no-pie`.
* A wrong relocation fails the link with a name, not a silent bad address. The loader is the second gate. See [[Loader]].
* Host tests compare `gxld` against `rust-lld` on the same inputs. A layout change that does not still match is not done.

## What to change

A new relocation rustc starts emitting gets a case in `gxld` and a differential test on the host before anyone boots it. The kernel loader does not grow a special case for one compiler version.

## Tests

`cargo test -p gxld`. `test-gxld` boots the ring-3 linker. `rustc_hello_runs` and `rustc_hello_typing_e2e` are the on-OS proof.

## Related

[[Runtime]] · [[rustc]] · [[Loader]]

Written from [`docs/LINKER.md`](https://github.com/linuts/galexy.os/blob/master/docs/LINKER.md).
