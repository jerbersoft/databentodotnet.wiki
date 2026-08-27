# Wiki Style Guide

**One question decides where anything is written: does this fact change when the code changes?**
If yes, it belongs in the repository, in the pull request that changes it. If no, it belongs
here.

Everything else on this page follows from that. It is the convention this wiki is held to, and
the reasoning is general enough to lift into another project.

---

## Why the question is the right one

**A wiki has no review gate.** Anyone with push access edits it directly — no pull request, no
diff, no reviewer. That is exactly what makes it good for a troubleshooting note somebody adds at
2am, and exactly what makes it wrong for a method signature.

The repository has the opposite properties. A change to `README.md` shows up in the diff beside
the code that motivated it, a reviewer sees both, and the two land together or not at all. A
change to `Live-Streaming` in this wiki lands whenever someone remembers.

So: **anything whose correctness is load-bearing, and which moves when the code moves, goes in the
repository.** Anything that stays true across versions, or that nobody will remember to update in
a pull request anyway, goes here.

### The single most common wiki mistake

**Putting the API reference in the wiki.** It is the most tempting page to write and it is wrong
within one milestone, because the wiki is not in the diff when the signature changes. A stale
signature is worse than no signature: a reader who finds nothing goes and looks, and a reader who
finds a wrong answer stops looking.

This wiki has no API reference page, on purpose. The XML doc comments are the reference, your IDE
is the browser, and neither can drift from the code because both *are* the code.

## Where things live in this project

| Content | Home | Why |
|---|---|---|
| What the project is, install, 20-line example | `README.md` | The first thing GitHub shows. Must be true of the commit it ships with |
| API reference | XML doc comments | Cannot drift; the compiler ships it |
| Design decisions and their reasoning | `ROADMAP.md` | Versioned with the design. A decision changing *is* a code change |
| Rust → .NET porting rules | `PORTING.md` | Same |
| Repository conventions and workflow | `CLAUDE.md` | Binds every contributor at the commit they are working on |
| Changelog of record | GitHub Releases (+ a `CHANGELOG.md`) | Generated from tags; must match what shipped |
| Licence, security policy, contributor guide | Repo root | GitHub surfaces these in its own UI; they must ship in the tarball |
| **How-to guides** | **This wiki** | Task-oriented, spans versions, grows from questions people ask |
| **Explanations of concepts** | **This wiki** | Why fixed-point prices, why `ref struct`. Stable across releases |
| **Troubleshooting** | **This wiki** | Grows one entry at a time, from real reports. Nobody adds these in a PR |
| **FAQ** | **This wiki** | Same. Driven by questions, not by commits |
| **Release narrative and upgrade notes** | **This wiki** | The part a changelog is bad at: what to *do* about a change |

## The four kinds of page

The [Diátaxis](https://diataxis.fr) taxonomy is the most useful thing written about documentation
structure, and its core claim is that four kinds of document serve four different needs and
should not be mixed:

| | Purpose | Reader is |
|---|---|---|
| **Tutorial** | Learning by doing | New, and needs a guaranteed-successful path |
| **How-to** | Achieving a goal | Competent, and has a specific task |
| **Reference** | Looking something up | Working, and needs a fact |
| **Explanation** | Understanding | Curious, and wants the why |

**A wiki is strongest at how-to and explanation, and weakest at reference.** That is the same
conclusion the coupling question reaches from a different direction, which is a good sign.

Mixing them is what makes documentation feel bad without anyone being able to say why: a tutorial
that stops to explain the memory model loses the beginner, and an explanation interrupted by
setup steps loses the reader who came to understand.

This wiki's pages map roughly:

- [Getting Started](Getting-Started) — tutorial
- [Live Streaming](Live-Streaming), [Decoding DBN Files](Decoding-DBN-Files),
  [Symbol Resolution](Symbol-Resolution) — how-to
- [Timestamps and Prices](Timestamps-and-Prices), [Zero-Copy and
  Allocation](Zero-Copy-and-Allocation) — explanation
- [Troubleshooting](Troubleshooting), [FAQ](FAQ) — lookup, which is reference's honest form when
  the facts are stable

## Conventions for pages here

### Lead with the answer

**First sentence, bold, says what the page is for.** A reader who lands from a search should know
within one line whether to stay. This is the same BLUF rule the repository's issue templates
enforce, applied to documentation.

Not: *"This page discusses various aspects of symbol resolution."*
But: *"Records carry a numeric `instrument_id`, not a ticker."*

### Link, never restate

**One canonical location per fact.** If it is in the README, link to the README. A second copy is
a second thing to update, and the copy is the one that goes stale, because the original is the one
in the diff.

When you find yourself about to explain the CRAM handshake on a third page, that is the signal
that it wants its own page and two links.

### Every page reachable in two clicks

Orphan pages are the wiki's chronic disease. GitHub auto-generates a page list, which is a
directory, not navigation.

- **`Home.md` is a map**, not a landing pad. Every page appears on it, grouped by what the reader
  is trying to do.
- **`_Sidebar.md` is on every page.** It is the only navigation most readers see.
- **`_Footer.md`** carries provenance: the repo link, the licence, and how to report a stale page.
- Every page ends with a **See also** linking its neighbours.

### Say which version a page describes

**A page with no version stamp is a page nobody can trust.** Where behaviour differs by version,
say so inline. Where a page describes something in flux, date it — [Release
Notes](Release-Notes) carries a "last updated against" line for this reason.

The footer states the default: pages describe `master`.

### Show working code

Every example here compiles against the current API. That is a promise, and the only way to keep
it is to write examples you have actually run.

If an example needs an ellipsis, use `// …` and make the surrounding lines real. Half-real code
that looks complete is worse than obviously-abbreviated code.

### Write down what was rejected

The most valuable sentences in this project's documentation are the ones explaining why something
*is not* there: no encoder, no `System.IO.Pipelines`, no `net11.0`, no automatic reconnection.
Each of those saves a future contributor a week and prevents a "fix" that reintroduces a solved
problem.

Decisions belong in `ROADMAP.md` and `PORTING.md`. What belongs here is the user-facing shadow:
*"there is no `Task<RecordRef>`, and there never can be"* is something a caller needs to know,
whether or not they care why.

## Editing this wiki

The wiki is a git repository. Clone it:

```sh
git clone https://github.com/jerbersoft/databentodotnet.wiki.git
```

Edit, commit, push. Changes are live immediately — there is no review, which is the whole reason
for the coupling rule above.

**Use the browser editor only for typos.** Anything longer wants a real editor, a spell check, and
a chance to read it back before it is published to everyone.

### Page naming

Filenames are titles, with hyphens for spaces: `Zero-Copy-and-Allocation.md` renders as
*Zero-Copy and Allocation*. Link with `[text](Page-Name)` — no `.md`, no leading slash.

**Renaming a page breaks every link to it, inside and outside the wiki**, and GitHub leaves no
redirect. Name it right the first time; if you must rename, grep the wiki for the old name and fix
the sidebar in the same commit.

### Links to the repository must be absolute

A relative link like `[ROADMAP.md](ROADMAP.md)` resolves inside the wiki and 404s. Use the full
URL: `https://github.com/jerbersoft/databentodotnet/blob/master/ROADMAP.md`.

### Reserved filenames

- `Home.md` — the landing page
- `_Sidebar.md` — navigation, rendered beside every page
- `_Footer.md` — rendered below every page

## Keeping it honest

A wiki decays quietly, because nothing fails when a page goes stale. Two habits are enough:

- **When a change makes a wiki page wrong, fix the page in the same session.** The pull request
  cannot enforce it, so the discipline has to.
- **File it as an issue when you cannot.** `type: docs`, with the page name. A stale page that is
  known to be stale is manageable; one nobody has noticed is not.

If a page needs to be correct badly enough that neither habit is sufficient, that page is telling
you it belongs in the repository. Move it.

### A stronger option, if drift becomes a real problem

Keep the wiki's source in the main repository — say `docs/wiki/` — and sync it to the wiki with a
GitHub Action on push to `master`. The wiki then gets pull-request review and lands in the same
commit as the code it describes, at the cost of a workflow and losing the browser editor.

Worth doing if pages start going stale faster than they get fixed. Not worth doing before that,
and it would need its own issue.

## See also

- [Home](Home) — the map this guide describes
- [`CLAUDE.md`](https://github.com/jerbersoft/databentodotnet/blob/master/CLAUDE.md) — the repository's conventions, including the BLUF rule this page borrows
- [Diátaxis](https://diataxis.fr) — the documentation taxonomy behind "the four kinds of page"
- [Keep a Changelog](https://keepachangelog.com) — the format recommended for the changelog that belongs in the repo
