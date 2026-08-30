# databentodotnet

A .NET client for [Databento](https://databento.com) market data — real-time streaming and
historical data, with a zero-copy DBN codec at its core.

**This wiki is the how-to and the why.** The reference material — API shape, design decisions,
the Rust→.NET mapping — lives in the repository, versioned with the code it describes. This wiki
holds the things that are true across versions: guides, explanations, troubleshooting, and the
release narrative. See the [Wiki Style Guide](Wiki-Style-Guide) for where the line falls and why.

> **Status: beta, published to NuGet at `0.9.0`.** All four packages, tagged `v0.9.0`
> (2026-08-30). The library is code complete — foundation, DBN codec, live streaming, the historical
> client and reference data, with full method-level parity against `databento-rs`.
> **It is `0.9.0` rather than 1.0.0 on purpose:** 1.0 undertakes not to break a 3,801-member public
> surface, and the beta is when that undertaking is still worth contesting. If something in the API
> is awkward to call, [an issue](https://github.com/jerbersoft/databentodotnet/issues) now is much
> cheaper than a major version later. Pin the exact version meanwhile.
> [Release Notes](Release-Notes) tracks what has landed.

---

## Start here

| Page | For |
|---|---|
| [Getting Started](Getting-Started) | Building the library, supplying an API key, and a first program that prints trades |
| [Live Streaming](Live-Streaming) | The full live-gateway session: connect, authenticate, subscribe, start, read |
| [Historical Data](Historical-Data) | The HTTPS API: pricing a request before sending it, streaming a range, batch jobs |
| [Reference Data](Reference-Data) | Security master, corporate actions, adjustment factors — and the one default that spends an entitlement |
| [Decoding DBN Files](Decoding-DBN-Files) | Reading `.dbn`, `.dbn.zst`, and `.dbn.frag` from disk or any stream |

## Guides

| Page | For |
|---|---|
| [Timestamps and Prices](Timestamps-and-Prices) | Nanoseconds, NodaTime, fixed-point prices, and the three sentinels that will bite you |
| [Symbol Resolution](Symbol-Resolution) | Turning an `instrument_id` back into a symbol, and why the timestamp you key on matters |
| [Zero-Copy and Allocation](Zero-Copy-and-Allocation) | What `RecordRef` guarantees, what the compiler enforces, and when to reach for `OwnedRecord` |

## Reference and help

| Page | For |
|---|---|
| [Troubleshooting](Troubleshooting) | Error messages and compiler diagnostics, with what each one actually means |
| [FAQ](FAQ) | Short answers to the questions that come up repeatedly |
| [Release Notes](Release-Notes) | Versioning policy, what shipped in each milestone, and where releases live |
| [Wiki Style Guide](Wiki-Style-Guide) | How this wiki is organised, and the conventions for adding to it |

---

## In the repository, not here

These are versioned alongside the code, reviewed in the pull request that changes the behaviour
they describe, and are deliberately **not** duplicated in this wiki:

| File | Contents |
|---|---|
| [`README.md`](https://github.com/jerbersoft/databentodotnet/blob/master/README.md) | What the project is, a 20-line example, target frameworks, how to build |
| [`ROADMAP.md`](https://github.com/jerbersoft/databentodotnet/blob/master/ROADMAP.md) | Milestones M0–M5, architecture, and every design decision with its reasoning |
| [`PORTING.md`](https://github.com/jerbersoft/databentodotnet/blob/master/PORTING.md) | The `databento-rs` → .NET mapping: what ports structurally, what does not, and why |
| [`CLAUDE.md`](https://github.com/jerbersoft/databentodotnet/blob/master/CLAUDE.md) | Repository conventions — the issue-first workflow, labels, the NodaTime rule, testing policy |
| XML doc comments | The API reference. Every public member carries one; your IDE is the reference browser |

**There is no separate API reference page in this wiki, on purpose.** A signature written here
would be a copy that no compiler checks and no pull request updates, and it would be wrong within
a milestone. The doc comments are the reference.

**There is no separate API reference *site* either, and that took longer to settle.** One was built
and then retired
([#70](https://github.com/jerbersoft/databentodotnet/issues/70)). A generated rendering does not
drift the way a hand-written page would — but it is a second surface to host, publish and keep
reachable for a fact the reader already has at the call site. `dotnet pack` ships the `.xml`
documentation file inside each package, so every comment reaches IntelliSense with nothing
published.

## Why this project exists

Databento maintains official clients for Python, C++, and Rust — but not .NET. This fills that
gap. The wire format is ported from the normative [`databento/dbn`](https://github.com/databento/dbn)
Rust implementation (0.68.0), and struct layouts are pinned against the `static_assert`s in
[`databento-cpp`](https://github.com/databento/databento-cpp) by a conformance test that runs on
every build.

## Getting help

- **A bug, or a missing capability** — [open an issue](https://github.com/jerbersoft/databentodotnet/issues/new/choose).
  The forms ask for a BLUF: one or two sentences at the top saying what is wrong and what should
  happen instead.
- **A question about Databento itself** — datasets, entitlements, billing, or the wire protocol —
  belongs with [Databento support](https://databento.com/docs), not here. This is a third-party
  client and has no special standing with the vendor.
