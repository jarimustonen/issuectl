---
created: 2026-11-29
updated: 2026-11-29
type: chore
status: open
priority: normal
lane: unlaned
---

# Repository fails its own doctor; release and intake docs describe stale facts

## Problem

The issuectl repository does not pass its own `issuectl doctor`, and two
pieces of its documentation describe things that are no longer true.

1. `issuectl doctor` (read-only) reports:
   - broken cross-references: `excessively-beneficial-owner: related → entirely-cowardly-aftermath`,
     `practically-truculent-music: related → incredibly-real-hour`;
   - an unknown frontmatter key `title` in `pidev-pi-skill-lifecycle`;
   - `.issuectl/AGENTS.md` not present (agent policy file opt-in).
2. `AGENTS.md` "Deploy means release" says the internal `issuectl-core`
   requirement in `crates/issuectl/Cargo.toml` is a caret requirement that
   Shipshape does not rewrite. It is an exact pin (`version = "=0.23.0"`).
   The paragraph should describe what is actually true now (verify against
   the release engine and the last release commits).
3. The bundled intake skill template
   (`crates/issuectl-core/templates/issue-intake-skill.md`) names `TODO.md`
   as the conductor's file. Repositories using issuectl do not necessarily
   have a `TODO.md`; the template should name the role (the conductor's
   handoff narrative) rather than a filename. Check the sibling templates
   for the same assumption.

## Done when

- `issuectl doctor` in this repository exits 0 (or any remaining finding is
  an explained, deliberate choice).
- The `AGENTS.md` release paragraph matches the actual dependency form.
- Templates no longer assume a `TODO.md`; dogfooded copies refreshed if the
  repository keeps them.
- Green gate passes.
