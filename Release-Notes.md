# Release Notes

**`0.1.0-alpha` is published.** Four packages on NuGet, the tag `v0.1.0-alpha.1`, and a
pre-release GitHub Release against it. This page holds the versioning policy, where releases live,
and the narrative for each one.

Last updated against `master`, 2026-08-30.

---

## Where releases will live

These are the canonical sources, in this order:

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
- **`0.9.0` — the beta** ([#74]). Parity with `databento-rs` is met, so the *code* condition for 1.0
  is satisfied; what is not yet known is whether the public surface is the right shape, because
  nothing has built against this library in anger. 0.9.0 is what buys that evidence.
- **`1.0` is reserved for full parity with `databento-rs`** — live, historical, and reference data
  — not for "it works". Parity turned out to be the cheaper half. The expensive half is the
  *promise*: 1.0 undertakes not to break a 3,801-member surface, which is why it waits on the beta
  rather than on the code.
- After 1.0, ordinary semver: breaking changes wait for a major.

**Why `0.9.0` and not `0.9.0-beta`.** A `-beta` suffix makes it a prerelease, and NuGet hides
prereleases from an ordinary `dotnet add package` unless the caller opts in. That friction lands on
exactly the people whose feedback the release exists to collect. `0.x` already tells both SemVer
tooling and human readers to expect change, so the suffix would buy a signal that is already there
and charge for it in adoption.

**The public API baseline moves at 1.0, not before.** `PublicAPI.Shipped.txt` should list a surface
we have undertaken not to break; `PublicAPI.Unshipped.txt` holds everything else. The dividing line
is not *published* — `0.1.0-alpha` is on nuget.org and `0.9.0` will be — but *promised*. Freezing the
surface in a file named *Shipped* during the beta would assert the opposite of what the beta is for.

The version is set in
[`Directory.Build.props`](https://github.com/jerbersoft/databentodotnet/blob/master/Directory.Build.props)
and all packages ship together at the same version. A consumer taking `.Live` and `.Dbn` at
different versions is not a configuration anyone tests.

---

## 0.1.0-alpha — 29 August 2026

*[Release](https://github.com/jerbersoft/databentodotnet/releases/tag/v0.1.0-alpha.1) ·
tag `v0.1.0-alpha.1` · commit `700145c`*

The first published version: `DatabentoDotNet.Dbn`, `.Live`, `.Historical` and `.Reference`, all
four at `0.1.0-alpha`. It contains milestones 0 through 4 — the codec, live streaming, the
historical client and reference data.

**Alpha means the surface can still change.** Pin the exact version. The public API is locked by an
analyzer ([#63]) so that any change to it is a diff somebody reads, but locked is not the same as
frozen: the lock reports changes, it does not forbid them. 1.0 is where that promise hardens.

**What was verified after publishing rather than assumed** ([#71]): all four install from a clean
feed into a fresh project and compile against their public API; the symbol packages are on the
symbol server and the PDBs download; SourceLink resolves to the commit; the XML documentation ships
inside each package; and no analyzer or build-only package leaks into a consumer's dependency graph.
One finding — `Microsoft.Extensions.DependencyInjection.Abstractions` reaches consumers of
`.Historical` and `.Reference`, because `Microsoft.Extensions.Logging.Abstractions` declares it and
on `net10.0` it is that package's only dependency. Not removable without withdrawing the public
`LoggerFactory`.

> **Known gap, tracked as [#72]:** the packages assert `Apache-2.0` and the repository has no
> `LICENSE` file, so the README's licence badges link to a 404 and GitHub reports no licence at all.
> Being fixed before 1.0.

### Milestone 4 — Reference data ✅

*15 of 16 issues closed, [milestone](https://github.com/jerbersoft/databentodotnet/milestone/5)*

Security master, corporate actions, and adjustment factors, over streaming zstd-JSONL.

- **`ReferenceClient`** with the three sub-clients, sharing `HistoricalClient` as its transport
  ([#48])
- **`security_master.get_range` and `get_last`** ([#54]), **`corporate_actions.get_range`**
  ([#55]) and **`list_events` / `list_enums`** ([#56]), **`adjustment_factors.get_range`** ([#53])
- **An optional end to the range**, which `DateTimeRange` could not express and so did not ([#49])
- **Nineteen enums** — twelve closed with fixed wire codes ([#50]), and seven open ones that must
  carry a code they do not recognise rather than reject it ([#51])
- **The 730-member code tables are generated**, from the vendored `list_enums` output, by a script
  in the repository rather than by hand ([#58], [#59])
- **Streaming zstd-JSONL**, and the client-side sort a stream genuinely cannot do ([#52])

Still open: [#57], the opt-in tests against the real reference API — `blocked` on a reference-data
subscription, which this account does not hold.

### Milestone 3 — Historical ✅

*18 issues, [milestone](https://github.com/jerbersoft/databentodotnet/milestone/4?closed=1)*

The full historical HTTPS client: metadata, symbology, timeseries and batch.

- **`HistoricalClient`** with Basic auth, URL construction, and structured error and warning
  handling ([#35])
- **`metadata.*`** — all ten discovery and billing endpoints, including `get_cost`, which prices
  the exact request you are about to send ([#36])
- **`symbology.resolve`** ([#37]), **`timeseries.get_range` and `get_range_to_file`** ([#38]), and
  **`batch.*`** with job submission, listing, and resumable parallel download ([#39])
- **`DateRange` and `DateTimeRange`** in NodaTime, with their two distinct wire renderings ([#33])
- **`MockHistoricalGateway`** ([#34]), and opt-in tests against the real API with a second gate on
  the billable ones ([#40], [#44])
- **A real bug the mock could never have found** ([#45]): `get_dataset_condition` reads `end_date`
  as *inclusive* while `DateRange` models it as exclusive. The mock had agreed with the client
  about it for as long as both existed, because the same reading of the documentation produced
  both. Fixing it taught the lesson twice — the obvious shared fix would have broken
  `list_datasets`, which turned out to be genuinely half-open, so the endpoint being changed was
  probed rather than the one next to it ([#46]).

**[#32] moved public types between assemblies.** Code that referenced `DatabentoDotNet.Live`'s
`Symbols` or `ApiKey` needs `DatabentoDotNet.Dbn` instead. The namespace is unchanged, so for most
callers this is a project reference, not a source change.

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

---

## In progress — Milestone 5, polish and 1.0

*9 of 13 issues closed, [milestone](https://github.com/jerbersoft/databentodotnet/milestone/6)*

Landed: the public API lock ([#63]), Native AOT verified by publishing and *running* a native binary
rather than by the analyzers alone ([#64]), four runnable samples ([#66]), the verification of the
published packages ([#71]), and this page ([#73]).

A documentation site was built ([#67]), cut to the API reference ([#69]) and retired ([#70]) inside
a single evening. Settled: **this wiki is the documentation, and the API reference is the XML doc
comments `dotnet pack` ships inside each package** — where they reach IntelliSense at the call site,
with nothing to host and nothing that can drift.

Also landed: the `LICENSE` file ([#72]) — the repository asserted Apache-2.0 in four published
packages while containing no copy of it, and GitHub's API reported `"license": null`. The text is now
in the repository *and* inside every package, alongside the SPDX expression rather than instead of
it.

Still open:

- [#74] — the `0.9.0` beta. Everything in the repository is at 0.9.0 and verified by packing; what
  remains is the tag, the release, and reserving the `DatabentoDotNet` ID prefix on nuget.org.
- [#65] — the live end-to-end latency benchmark. The harness is merged and tested against the mock
  gateway; the measurement itself needs an open market and has not been run.
- [#68] — `0.x` → `1.0.0`, last because it is the step that cannot be taken back, and now gated on
  what the beta finds rather than on any remaining code.

[#40]: https://github.com/jerbersoft/databentodotnet/issues/40
[#74]: https://github.com/jerbersoft/databentodotnet/issues/74
[#44]: https://github.com/jerbersoft/databentodotnet/issues/44
[#45]: https://github.com/jerbersoft/databentodotnet/issues/45
[#46]: https://github.com/jerbersoft/databentodotnet/issues/46
[#48]: https://github.com/jerbersoft/databentodotnet/issues/48
[#49]: https://github.com/jerbersoft/databentodotnet/issues/49
[#50]: https://github.com/jerbersoft/databentodotnet/issues/50
[#51]: https://github.com/jerbersoft/databentodotnet/issues/51
[#52]: https://github.com/jerbersoft/databentodotnet/issues/52
[#53]: https://github.com/jerbersoft/databentodotnet/issues/53
[#54]: https://github.com/jerbersoft/databentodotnet/issues/54
[#55]: https://github.com/jerbersoft/databentodotnet/issues/55
[#56]: https://github.com/jerbersoft/databentodotnet/issues/56
[#57]: https://github.com/jerbersoft/databentodotnet/issues/57
[#58]: https://github.com/jerbersoft/databentodotnet/issues/58
[#59]: https://github.com/jerbersoft/databentodotnet/issues/59
[#63]: https://github.com/jerbersoft/databentodotnet/issues/63
[#64]: https://github.com/jerbersoft/databentodotnet/issues/64
[#65]: https://github.com/jerbersoft/databentodotnet/issues/65
[#66]: https://github.com/jerbersoft/databentodotnet/issues/66
[#67]: https://github.com/jerbersoft/databentodotnet/issues/67
[#68]: https://github.com/jerbersoft/databentodotnet/issues/68
[#69]: https://github.com/jerbersoft/databentodotnet/issues/69
[#70]: https://github.com/jerbersoft/databentodotnet/issues/70
[#71]: https://github.com/jerbersoft/databentodotnet/issues/71
[#72]: https://github.com/jerbersoft/databentodotnet/issues/72
[#73]: https://github.com/jerbersoft/databentodotnet/issues/73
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
6. Tag `v0.x.y`, push the tag, and write the GitHub Release against it. Publishing a release runs
   `publish.yml`.
7. **Confirm the run actually published.** Two things learned cutting `0.1.0-alpha`:
   `dotnet nuget push "nupkg/*.nupkg"` sends the adjacent `.snupkg` on its own, so symbols need no
   separate step — but `--skip-duplicate` means a re-run where every package already exists reports
   **success having pushed nothing**, symbols included, because a skipped primary push skips its
   symbol package too. A green tick is not evidence a version reached the feed. Read the log.
8. Install each package into a throwaway project from a clean feed and compile against it, with
   `NUGET_PACKAGES` pointed at an empty directory so nothing resolves from the local build. [#71]
   has the method.
9. Update this page with the narrative and any upgrade notes.

> **The licence half of this is fixed; the lesson it taught is not.** This page recommended a
> `LICENSE` file before anything was published, `0.1.0-alpha` shipped without one anyway, and four
> packages spent their first days asserting Apache-2.0 against a repository whose licence badges
> linked to a 404 and whose GitHub API entry read `"license": null`. What changed it was [#72] —
> an issue. That is the whole difference: a recommendation with nothing tracking it does not stop a
> release, which is why the checklist above is a checklist and not a paragraph.
>
> **Still recommended, still needing issues first:** `CONTRIBUTING.md` and `SECURITY.md` are the
> other two files GitHub surfaces in its own UI, and this repository has neither.

## See also

- [`ROADMAP.md`](https://github.com/jerbersoft/databentodotnet/blob/master/ROADMAP.md) — what each milestone contains, and every design decision with its reasoning
- [Milestones](https://github.com/jerbersoft/databentodotnet/milestones) — live progress bars
- [Wiki Style Guide](Wiki-Style-Guide) — why the changelog belongs in the repo and this page does not
