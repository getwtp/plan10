# Plan 10

Plan 10 is the app standard: an app is a wasm module started with `argv` and a handle table of what it was granted, and it talks to the world through seven calls and nothing else. Everything is a handle — files, sockets, other apps, the display — and what a handle means is decided by a protocol on top, not by the kernel, which routes bytes and refuses what was not granted. Apps declare dependencies in a manifest and reach one another only by a name they were granted, so one app cannot see another because there is no directory to ask.

**Everything is a handle. The kernel does six things and understands none of them.**

## The calls

Seven entry points. That is the whole ABI.

| Call | Signature | What it does |
|---|---|---|
| `open` | `int open(const char *name, int flags)` | resolves a name against the app's grants; returns a handle, or `-errno` |
| `read` | `int read(int h, void *buf, int len)` | returns bytes, `0` at end, or `-errno` |
| `write` | `int write(int h, const void *buf, int len)` | writes bytes to the handle |
| `poll` | `int poll(struct pollfd *fds, int n, int ms)` | readiness on any handle |
| `close` | `int close(int h)` | releases the handle |
| `ioctl` | `int ioctl(int h, uint32_t op, void *arg)` | protocol verbs: everything else |
| `spawn` | `int spawn(const char *name, char **argv)` | returns a handle to the child's control channel |

`ioctl` is where a small kernel stays small honestly: `mkdir`, `lseek`, `stat`, "create a window", "commit a frame" are all ops on a handle, defined by the protocol that owns that handle, never by the kernel.

An op code is `u32`: the high 16 bits are a namespace, the low 16 the operation. `0x0001` is `file v1`, `0x0002` is `display v1`, and `0x0000` is reserved for the kernel and empty in v1. `ioctl-codes.json` is the normative registry of every code; the doc comments in `abi.wit` mirror it, so codegen reads the JSON and never parses a comment.

`open` takes a name, and the broker resolves it against the app's grants:

| Name | Opens a handle to |
|---|---|
| `file:/data/save.db` | a file in the app's own storage bucket |
| `tcp:example.com:443` | a TCP stream through whatever adapter the host has |
| `svc:display` | the installed display server (a running app) |
| `svc:fs` | the installed filesystem service, for mounts and user-picked directories |
| `chan:<token>` | a channel another app handed over |

No name is guessable and no name is global.

## What a handle is

A handle is an index into the app's table. Files, sockets, other apps, the display — all handles. What a handle *means* is decided by a protocol on top, not by the kernel. The kernel routes bytes and refuses what was not granted.

## Conformance

A host is conformant when a test program can say yes to all of:

1. `open` of an ungranted name returns `-EACCES`.
2. `read`/`write`/`poll`/`close` move bytes and report readiness correctly.
3. `ioctl` of an unknown op returns `-ENOTSUP` rather than trapping.
4. `spawn` of a package requesting more capabilities than the parent holds returns `-EPERM`.
5. `open("svc:display")` yields a handle that speaks `display v1`.
6. A package whose digest does not match its signature does not launch.

Six checks. If a host passes them, everything written against this document runs on it.

## Status

Draft v0.3, extracted from the Plan 10 design draft of 2026-12-15, with the draft's open questions ruled on. Nothing is implemented, and no host is conformant yet. Every package here is 0.1.0: nothing is 1.0 until a second implementer passes conformance.

## Files

- `abi.wit` — the seven calls, the handle type, the error codes, and the `ioctl` ops the standard names.
- `display.wit` — the `display v1` protocol: five ops and their payload shapes.
- `file.wit` — the `file v1` protocol: three ops on a `file:` handle.
- `ioctl-codes.json` — the normative registry of ioctl codes: namespaces and every op.
- `manifest.schema.json` — JSON Schema for the package manifest.
- `conformance.md` — the six checks, what each proves, and how to test them without this code.
- `STATUS.md` — the open questions the draft leaves unanswered.
- `LICENSE` — AGPL-3.0. `LICENSE-spec` — CC BY 4.0, for this specification.
