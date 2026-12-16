# Conformance

A host is conformant when a test program can say yes to all of six checks. If a host passes them, everything written against this document runs on it.

Each check below states what it proves, the behaviour a host must show, and how a stranger verifies it without any of our code. Three file ops (`mkdir`, `lseek`, `stat`) are `file v1`, in `file.wit`; whatever serves the `file:` name scheme implements it, whether that is a host's own filesystem service or a mount.

---

## 1. `open` of an ungranted name returns `-EACCES`

**Proves.** The broker resolves every name against the app's grants before anything else happens, and the app's view is limited to what its manifest declared. A name the app was not granted is refused, not attempted.

**The host must.** On an `open` whose name is outside the app's `caps`, return `-EACCES` (13), allocate no handle, and touch no resource: no connection attempt, no storage lookup, no service start. The handle table of the app is unchanged afterwards. This holds for every name form — `file:`, `tcp:`, `svc:`, `chan:` — and it holds for a name that exists and is granted to some other app.

**How a stranger tests it.** Write a manifest granting only `file:own`, and a wasm module that calls `open("tcp:example.com:443")`, records the return value, and exits. Package it with any toolchain that emits imports of this shape, install it, and run it. The expected result is `-EACCES` and no outbound connection in the host's network log; a hang, a connection, or a trap is a failure of this check.

---

## 2. `read`/`write`/`poll`/`close` move bytes and report readiness correctly

**Proves.** The byte path is real and ordered: what one end writes is what the other end reads, end of stream is reported as end of stream, and readiness reported by `poll` matches what a subsequent `read` can actually do.

**The host must.** Move bytes through a handle without loss, reordering or duplication. `read` returns end of stream (`0`) after the last byte rather than blocking or erroring. `poll` with a timeout of `-1` blocks until at least one handle is ready, `poll` with `0` returns immediately, and the count it returns matches the entries whose `revents` were set. A handle with data waiting is reported readable; a handle with no data is not. `close` releases the handle.

**How a stranger tests it.** Two directions, no host-specific code. Write a known byte sequence to a `chan:` or `file:` handle, read it back, and compare. Then, on a display or channel handle with nothing pending, call `poll` with a `0` timeout and expect no readable entry, send one message from the far side, and expect the next `poll` to report it. Poll-then-read agreement is the whole check: no read may return data that `poll` did not just report.

---

## 3. `ioctl` of an unknown op returns `-ENOTSUP` rather than trapping

**Proves.** The op space is open, and an open space is survivable: an app built against a newer protocol gets a refusal, not a dead instance. This is what lets the kernel stay small honestly — it never has to know the verbs, so it must never diverge on one.

**The host must.** On an `ioctl` whose op the owning protocol does not implement — including an op no protocol owns at all — return `-ENOTSUP` (95) to the caller and leave the handle usable. No trap, no instance termination, no partially applied effect. A subsequent valid op on the same handle must still succeed.

**How a stranger tests it.** Open any granted handle, call `ioctl` with a large arbitrary op value and an empty payload, record the return, then call a known-good op on the same handle (for instance `create-window` on `svc:display`). The test passes when the first call returns `-ENOTSUP` and the second still works; it fails if the module traps, the host dies, or the handle is poisoned.

---

## 4. `spawn` of a package requesting more capabilities than the parent holds returns `-EPERM`

**Proves.** Capabilities only narrow. A child never gets more capabilities than its parent, so no app can manufacture authority it was never granted, and an app that holds one grant cannot use it to climb to another.

**The host must.** Compare the capabilities the named package requests against those the calling app holds. A child may request any capability that is a **specialization** of one the parent holds — `tcp:*` → `tcp:example.com:443` is allowed — and none that is a **generalization** of it: `tcp:example.com:443` → `tcp:*` is refused, as is any request the parent does not hold at all. On refusal, return `-EPERM` (1) and start nothing: no handle, no control channel, no entry in the table. The comparison is on grants, never on names.

**How a stranger tests it.** Both directions. Install a parent package holding only `file:own` and a child requesting `tcp:*`; have the parent `spawn` the child, print the return, and check the host's app list. Expected: `-EPERM`, and the child never appears. Then a parent holding `tcp:*` and a child requesting `tcp:example.com:443` — the same call must succeed and return a control channel handle. Finally a parent holding `tcp:example.com:443` and a child requesting `tcp:*`: refused with `-EPERM`. A host that passes only the first or only the second is not conformant.

---

## 5. `open("svc:display")` yields a handle that speaks `display v1`

**Proves.** The display is an app behind a published protocol, not a syscall and not an API to link against. Any client can drive any server, which is the reason this protocol is in the standard at all.

**The host must.** Return a handle for `svc:display` to any app granted that name, and speak the five ops of `display v1` on it, with the window being that handle: `create-window` (`0x00020001`) and `set-title` (`0x00020003`) and `destroy-window` (`0x00020004`) as `ioctl` ops with the payloads in `display.wit`, `commit-frame` (`0x00020002`) as one write of `u32 width`, `u32 height`, `u32 byte_len` and `byte_len` RGBA8 pixels, and `input-event` as 32-byte records read from the handle. A `byte_len` that is not `width * height * 4` is `EINVAL` (22). A conformant client code path that knows only the documented payloads must get a window on screen, see its frame committed, receive input events as they happen, and be able to title and destroy the window. An op the server does not implement returns `-ENOTSUP` (95) (check 3).

**How a stranger tests it.** Take a wasm module that opens `svc:display`, issues `create-window` with `{ w: 800, h: 600, title: "editor" }`, writes one frame of pixels, and drains input events into a 64-byte buffer with `poll` and `read`. Run it on the host under test and repeat it against a second host. The check passes when the same module, unmodified, shows a window and echoes the events it receives on both.

---

## 6. A package whose digest does not match its signature does not launch

**Proves.** The signature covers the bytes that will execute. A package cannot be altered between signing and launch, so the digest a signed index pins is the digest the host runs.

**The host must.** Compute the package digest, verify the detached signature over it, and refuse to launch on any mismatch or any missing signature — the app does not start, no code from it runs, and no capability it asked for is granted or exercised. The refusal is reported to whoever asked for the launch; it is not a trap inside the package. A matching digest and valid signature launch normally, so the check is not passed by refusing everything.

**How a stranger tests it.** Take any package that launches, flip one byte in `app.wasm` inside the tarball, and ask the host to launch it. Expected: no launch, no output from the app, an error at the launch site. Then flip the byte back and confirm it launches; that second half is what distinguishes a conformant host from one that cannot verify signatures at all.

---

Six checks. If a host passes them, everything written against this document runs on it.
