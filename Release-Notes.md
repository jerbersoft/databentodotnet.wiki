# Release Notes

**Nothing has been released yet.** The version is `0.1.0-alpha`, there are no git tags, no GitHub
Releases, and nothing on NuGet. This page holds the versioning policy, where releases will live
once they exist, and what has landed on `master` so far.

Last updated against `master`, 2026-08-27.

---

## Where releases will live

When there is a first release, these are the canonical sources, in this order:

1. **[GitHub Releases](https://github.com/jerbersoft/databentodotnet/releases)** — the release of
   record. Generated from a tag, listing the issues closed since the previous one.
2. **NuGet** — `DatabentoDotNet.Dbn`, `.Live`, `.Historical`, `.Reference`, versioned together.
3. **This page** — the narrative: what changed for *you*, what to do about it, and the upgrade
   notes that do not fit a changelog line.

**This page is not the changelog.** A mechanical list of changes belongs in the repository, in the
commit that makes the change, where a reviewer sees it move. What belongs here is the part a
changelog is bad at: why a breaking change was made, and what to do about it. See the
[Wiki Style Guide](Wiki-Style-Guide) for the general rule.

> **Recommended, not yet done:** the repository has no `CHANGELOG.md`. Adding one in
> [Keep a Changelog](https://keepachangelog.com) format, maintained in the pull request that makes
> each change, would give the mechanical list a home that reviewers see. That needs an issue
> first, per the repository's own workflow.

## Versioning policy

**Semantic versioning, with the usual pre-1.0 caveat: the minor version is where breaking changes
go until 1.0.**

- **`0.x` — now.** The public API will change. Pin an exact version. Breaking changes are labelled
  `breaking-change` on their issue and tracked closely.
- **`1.0` is reserved for full parity with `databento-rs`** — live, historical, and reference data
  — not for "it works". That is milestone M5.
- After 1.0, ordinary semver: breaking changes wait for a major.

The version is set in
[`Directory.Build.props`](https://github.com/jerbersoft/databentodotnet/blob/master/Directory.Build.props)
and all packages ship together at the same version. A consumer taking `.Live` and `.Dbn` at
different versions is not a configuration anyone tests.

---

## Unreleased

Everything below is on `master` and available by project reference. Nothing has been tagged.

### Milestone 2 — Live streaming ✅

*17 issues, [milestone](https://github.com/jerbersoft/databentodotnet/milestone/3?closed=1)*

A complete live-gateway client: connect, CRAM handshake, subscribe, start a session, and read
records with no allocation per record.

- **`LiveClient`** with the full session lifecycle — `ConnectAsync`, `AuthenticateAsync`,
  `SubscribeAsync`, `StartAsync`, `ReconnectAsync`, `ResubscribeAsync`, `CloseAsync` ([#19],
  [#20], [#21], [#22], [#23])
- **Two record loops.** `FillBufferAsync` + `TryNextRecord` for zero-copy, `RecordsAsync()` for an
  `await foreach` over heap copies ([#22])
- **Subscriptions** with 500-symbol chunking, `is_last` framing, and client-side validation that
  rejects a bad combination before anything reaches the socket ([#21])
- **Heartbeats, read timeouts, and slow-reader behaviour**, with `EffectiveReadTimeout` exposed so
  the derived budget can be read back ([#23])
- **NodaTime throughout**, enforced by an analyzer that fails the build on any BCL date/time type
  ([#17])
- **`RecordRef.IndexTs`** — the correct per-schema index timestamp, so a symbol lookup cannot
  silently key on `ts_event` ([#14])
- **`ISymbolIndex`** — resolve a symbol for any decoded record without knowing which map is
  answering ([#13])
- **The async read seam** decided before the socket loop was written: `SpaceMemory()` over a
  `MemoryManager<byte>`, not `System.IO.Pipelines` ([#15])
- **`MockLiveGateway`**, ported from upstream's harness and landed *before* the client ([#18])
- **Opt-in real-gateway tests** with two independent gates, so no test starts a billable session
  without its own opt-in ([#25])
- **The zero-allocation guarantee is measured**, not asserted-to — including a test that the
  measurement itself notices a deliberate allocation ([#28])

### Milestone 1 — DBN codec ✅

*8 issues, [milestone](https://github.com/jerbersoft/databentodotnet/milestone/2?closed=1)*

- **Twenty-one record structs**, every one with its `WireSize` asserted against the
  `static_assert` values in `databento-cpp` ([#3])
- **Enums and publisher tables**, with numeric validators for `Publisher`, `Dataset`, and `Venue`
  ([#2], [#11])
- **Metadata decode and encode** ([#4])
- **The incremental decoder** — `AlignedBuffer` over a `ulong[]` for guaranteed 8-byte alignment,
  and the state machine over it ([#5])
- **`TsSymbolMap` and `PitSymbolMap`** for `instrument_id` ↔ symbol resolution ([#6])
- **The `net11.0` target dropped** until .NET 11 is GA, because it was compiled nowhere ([#16])

Conformance: every `.dbn`, `.dbn.zst`, and `.dbn.frag` fixture in the vendored corpus (71 files
from `databento/dbn` 0.68.0) decodes, and yields the record counts upstream reports.

### Milestone 0 — Foundation ✅

*1 issue* — solution layout, CI across Linux, macOS, and Windows, and packaging ([#1]).

### Milestone 3 — Historical 🚧

*7 of 14 issues closed, [milestone](https://github.com/jerbersoft/databentodotnet/milestone/4)*

Landed: the `DatabentoDotNet.Historical` project skeleton, `DateRange` and `DateTimeRange` in
NodaTime with their two wire renderings ([#33]), the mock historical gateway ([#34]), and the move
of `Symbols`, `ApiKey`, and `UserAgent` out of `.Live` into `.Dbn` where both clients can reach
them ([#32]).

Still open: the client itself with Basic auth and error handling ([#35]), `metadata.*` ([#36]),
`symbology.resolve` ([#37]), `timeseries.get_range` ([#38]), and `batch.*` ([#39]).

**[#32] moved public types between assemblies.** Code that referenced `DatabentoDotNet.Live`'s
`Symbols` or `ApiKey` needs `DatabentoDotNet.Dbn` instead. The namespace is unchanged, so for most
callers this is a project reference, not a source change.

### Milestone 4 — Reference data ⏳

Not started. Security master and corporate actions. A 1.0 blocker.

### Milestone 5 — Polish and 1.0 ⏳

Not started, two issues open.

[#1]: https://github.com/jerbersoft/databentodotnet/issues/1
[#2]: https://github.com/jerbersoft/databentodotnet/issues/2
[#3]: https://github.com/jerbersoft/databentodotnet/issues/3
[#4]: https://github.com/jerbersoft/databentodotnet/issues/4
[#5]: https://github.com/jerbersoft/databentodotnet/issues/5
[#6]: https://github.com/jerbersoft/databentodotnet/issues/6
[#11]: https://github.com/jerbersoft/databentodotnet/issues/11
[#13]: https://github.com/jerbersoft/databentodotnet/issues/13
[#14]: https://github.com/jerbersoft/databentodotnet/issues/14
[#15]: https://github.com/jerbersoft/databentodotnet/issues/15
[#16]: https://github.com/jerbersoft/databentodotnet/issues/16
[#17]: https://github.com/jerbersoft/databentodotnet/issues/17
[#18]: https://github.com/jerbersoft/databentodotnet/issues/18
[#19]: https://github.com/jerbersoft/databentodotnet/issues/19
[#20]: https://github.com/jerbersoft/databentodotnet/issues/20
[#21]: https://github.com/jerbersoft/databentodotnet/issues/21
[#22]: https://github.com/jerbersoft/databentodotnet/issues/22
[#23]: https://github.com/jerbersoft/databentodotnet/issues/23
[#25]: https://github.com/jerbersoft/databentodotnet/issues/25
[#28]: https://github.com/jerbersoft/databentodotnet/issues/28
[#32]: https://github.com/jerbersoft/databentodotnet/issues/32
[#33]: https://github.com/jerbersoft/databentodotnet/issues/33
[#34]: https://github.com/jerbersoft/databentodotnet/issues/34
[#35]: https://github.com/jerbersoft/databentodotnet/issues/35
[#36]: https://github.com/jerbersoft/databentodotnet/issues/36
[#37]: https://github.com/jerbersoft/databentodotnet/issues/37
[#38]: https://github.com/jerbersoft/databentodotnet/issues/38
[#39]: https://github.com/jerbersoft/databentodotnet/issues/39

---

## The release checklist

For whoever cuts the first one. Not automated yet.

1. Every issue in the milestone is closed, and the milestone itself is closed.
2. `dotnet build` and `dotnet test` are green on all three CI platforms, with zero warnings —
   `TreatWarningsAsErrors` means a warning is already a failure.
3. Version set in `Directory.Build.props`. Drop `VersionSuffix` for a stable release.
4. Benchmarks run and the throughput and allocated-bytes numbers recorded, so a later regression
   has something to be a regression *from*.
5. `dotnet pack -c Release`, and the resulting `.nupkg` inspected — it should carry the `.snupkg`
   symbol package and SourceLink metadata.
6. Tag `v0.x.y`, push the tag, and write the GitHub Release against it.
7. Update this page with the narrative and any upgrade notes.

> **Also recommended, also needing issues first:** the repository declares
> `PackageLicenseExpression=Apache-2.0` but has **no `LICENSE` file**. A package asserting a
> licence the repository does not contain should be fixed before anything is published. A
> `CONTRIBUTING.md` and a `SECURITY.md` are the other two files GitHub surfaces in its own UI and
> that this repository does not yet have.

## See also

- [`ROADMAP.md`](https://github.com/jerbersoft/databentodotnet/blob/master/ROADMAP.md) — what each milestone contains, and every design decision with its reasoning
- [Milestones](https://github.com/jerbersoft/databentodotnet/milestones) — live progress bars
- [Wiki Style Guide](Wiki-Style-Guide) — why the changelog belongs in the repo and this page does not
