---
created: 2026-11-29
updated: 2026-11-29
type: chore
status: done
priority: normal
lane: unlaned
closed: 2026-11-29
---

# project-canon doctor fails §24: deferrals name closed or missing issues

## Problem

`project-canon doctor` fails canon §24 ("a stated blocker is re-verified, never inherited") in this
repository. Each finding is a deferral phrase that names an issue which is missing or no longer open
(location → named slug):

- `CHANGELOG.md:1008` → `unreasonably-attractive-star` (missing)
- `CHANGELOG.md:372` → `warn-reserved-notes-section` (status done)
- `CHANGELOG.md:532` → `standard-intake-flow` (status done)
- `CHANGELOG.md:538` → `standard-intake-flow` (status done)
- `crates/issuectl-core/src/dag.rs:996` → `a-front` (missing)

Some are probably stale (the owning issue was closed or renamed and the comment still defers to it), some
are historical text (released CHANGELOG sections, test fixtures) and some may be ordinary prose that only
looks like an `<slug> issue` reference.

## Done when

- Each finding is resolved by what is true now: a stale deferral is removed (work done) or re-pointed to an
  open local owner (filed if real and missing, unlaned); historical or example text is annotated with
  `canon:s24-allow: <reason>` as the canon prescribes; prose that the detector misreads is rephrased only if
  that reads as well, otherwise reported as a detector false positive.
- `project-canon doctor` passes §24 here.

## Result

None of the findings guarded unfinished work; each named a completed or archived issue, quoted
history, or was prose the detector misread. No behaviour changed.

- Released CHANGELOG entries citing their originating issue (`(issue: @slug)`) are provenance, not
  deferrals: annotated inline with `canon:s24-allow`. Entry text unchanged.
- Code comments citing the fix that already landed (`doctor/core.rs`, `doctor/doctor_tests.rs`)
  now read as history ("fixed in @slug") instead of an `issue: @slug` owner reference.
- `dag.rs` test comment, `mutate/intake_migrate.rs` and `cmd/read.rs` were detector misreads
  (`issue` followed by a fixture slug, by a label name on the next comment line, or by the adjective
  `hand-edited`); rephrased with the same meaning.
- `issues/homebrew-tap-stale` quotes a removed `dist-workspace.toml` comment in a closed issue:
  annotated as quoted history. This issue's own finding list was reformatted so it no longer quotes
  the detector phrase.

`project-canon doctor .` now passes §24. The remaining `canon.s22` warning is the core/cli split
naming, deliberately rejected in ADR 0002.
