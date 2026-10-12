# Session

Everything you meet after the kernel has drawn the login screen. Init owns the seats. A password fills in a shell. The shell is a program, and it runs other programs by holding Caps.

## The map

| Page | What you came here to change |
| --- | --- |
| [[Init and seats]] | The orphan root, F1–F12, respawn |
| [[Login]] | Passwords, lockout, idle lock, the volume |
| [[Shell]] | The line you typed, and what program it became |
| [[Jobs]] | Foreground, Ctrl-C, background |
| [[Services]] | `svc`, the service table, shutdown |
| [[Adding a service]] | A ramdisk program init will supervise |

The user's view of the same seat is [[First session]]. The tour is [[Demo]].

## The shape

```text
init
  ├── shell … shell12    F1–F12, restart
  ├── stamp              once, at boot
  ├── probe              restart, after svc start
  └── spare              ignore
```

Init is the parent. When a seat exits, init starts another logged-out shell on that key. Idle lock does not exit the seat. The password opens the same shell. `stamp`, `probe`, and `spare` are the other children. `svc status shell` asks about one of them by name. See [[Services]].

A logged-in shell holds tokens for its home tree and a handful of grants: query, loader, and, for admin while init is down, power. A program it starts receives a slice of that, decided on [[Shell]].

## Adding a session page

One concept, the seven sections from [[Home]], a row in the table above, and a sidebar line under **Session**. A new shell command usually belongs as a paragraph on [[Shell]] and [[First session]], not as its own page, until it grows a mechanism of its own.

## Related

[[Model]] · [[Login]] · [[Init and seats]]
