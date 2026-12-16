# Status open questions

Draft v0.3, 2026-12-15. Nothing is implemented and no host is conformant. The questions below are the design draft's open questions, verbatim, with a line on why each is still open.

## 1. Does `spawn` belong in v1, or is one app per boot enough until the display protocol is settled?

Still open because the draft both asks this and depends on the answer: conformance check 4 requires `spawn` to refuse a package requesting more capabilities than the parent holds, and the third rule of "How apps depend on other apps" is a parent spawning a child and passing it a channel handle. Whether that is v1 or later is not decided in the draft.

## 2. Is `write`d pixels enough for `commit-frame` in v1, or does it need shared-memory surfaces from the start (which forces cross-origin isolation)?

Still open because the draft allows both readings in one phrase — `commit-frame` is "(shared-memory or `write`d pixels)" — and names no pixel format, stride or size either way. The cost of choosing shared memory is stated (cross-origin isolation) and not weighed.

## 3. Must a conformant host have a raw-TCP adapter, or may `open("tcp:…")` mean HTTP-only on some hosts?

Still open because the name table describes `tcp:` as "a TCP stream through whatever adapter the host has" and the draft never says whether raw streams are required of every host or only of those that have the adapter. The conformance checks do not test it.

## 4. What is this called?

Still open because the draft records the name as a decision and a joke in the same line — Plan 10, decided 2026-12-16, borrowed from an Ed Wood film the way Bell Labs borrowed it — while the same draft fixes the crate name `plan10`, the loader CLI `p10`, and leaves an OS built on top to get its own name. This repository and its package ids use `plan10` and `display v1` throughout, so a rename would move with them.
