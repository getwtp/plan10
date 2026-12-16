# Status

Draft v0.3, 2026-12-15, with the draft's open questions ruled on. Nothing is implemented and no host is conformant. Every package is 0.1.0.

## The draft's open questions

Verbatim, each with a line on where it stands.

1. **Does `spawn` belong in v1, or is one app per boot enough until the display protocol is settled?**
   Still open. The draft both asks it and depends on the answer: conformance check 4 requires `spawn` to refuse a widening package, and the third rule of "How apps depend on other apps" is a parent spawning a child. It stays in the ABI as written until ruled otherwise.

2. **Is `write`d pixels enough for `commit-frame` in v1, or does it need shared-memory surfaces from the start (which forces cross-origin isolation)?**
   Half answered. The payload is pinned to written pixels — one `write`, RGBA8, `byte_len` = `width * height * 4` — so shared-memory surfaces are not in v1's protocol. Whether written pixels are *enough* at real frame rates is still open.

3. **Must a conformant host have a raw-TCP adapter, or may `open("tcp:…")` mean HTTP-only on some hosts?**
   Still open. The name table says "a TCP stream through whatever adapter the host has", and no conformance check tests for raw streams.

4. **What is this called?**
   Still open. The draft fixes the crate `plan10`, the CLI `p10`, and leaves an OS on top to get its own name. This repository and its package ids use `plan10` and `<protocol> v1`, so a rename moves with them.

## Ruled on 2026-12-16

`schema` is the integer `1` and required. `ioctl` codes are `u32`: namespace in the high 16 bits, op in the low 16; `0x0000` is the kernel and empty in v1, `0x0001` is `file v1`, `0x0002` is `display v1`. The file ops belong to whatever serves `file:` (`file.wit`). The window is the handle. A child may request a specialization of a grant it holds and never a generalization. errno values are the Linux numbers. `commit-frame`, `input-event` and `create-window` payloads are pinned in `display.wit`.

## Still ambiguous

- WIT has no constant declarations, so the op codes live in doc comments and generated bindings will not carry them.
- `file v1`'s three ops have codes but no payload shapes.
- `timestamp_us` has no stated clock domain.
- Pointer `c`/`d` have no stated coordinate space, and the wheel delta in `b` has no unit or sign.
- There is no event kind for composed text, so IME text has nowhere to go in the four kinds.
- A frame is always a full window; there are no damage rectangles.
- `ENOSYS` versus `ENOTSUP` is drawn as "the host lacks the verb" versus "the protocol lacks the op", a boundary the draft does not draw.
