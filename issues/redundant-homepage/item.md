---
created: 2026-12-01
updated: 2026-12-01
type: chore
status: done
priority: normal
lane: unlaned
closed: 2026-12-01
---

# Cargo warns redundant_homepage on every build

## Problem

Cargo 1.100 warns `redundant_homepage` on every build of every crate in this workspace: the workspace sets
`homepage` to the same URL as `repository`, and the member crates inherit it. The warning is noise in every gate
and release log.

## Done when

- `homepage` is removed where it only repeats `repository` (workspace and member manifests), and no build warns
  `redundant_homepage`.
- Nothing that reads `homepage` regresses: the cargo-dist plan / Homebrew formula still carries a homepage URL
  (cargo-dist falls back to `repository`; verify), `dist generate --check` passes where the repo uses it, and
  `shipshape audit` does not lose a readiness point.
- Green gate passes.
