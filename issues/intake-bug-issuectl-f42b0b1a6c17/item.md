---
created: 2026-12-12
updated: 2026-12-12
type: bug
reporter: jari
status: untriaged
priority: normal
provenance: agent:portfolio-wrapup
source_ref: agent:portfolio-wrapup/reporter:jari/id:issuectl-lane-seq-string-2026-12-12
---

# update refuses to fix the lane_seq type error that its own warning tell…

## Description

update refuses to fix the lane_seq type error that its own warning tells you to fix with update

An issue whose frontmatter has `lane_seq: '0'` (a quoted string) produces this warning in `dag`, `list` and `doctor`:

    lane_seq must be an integer to affect `issuectl dag` ordering — the current value is ignored (set it with `issuectl update --lane-seq <int>`)

Reproduce: set `lane_seq: '0'` in an issue, then run `issuectl update <slug> --lane-seq 0`.

Observed: the update fails with `corrupt issue: <path>: lane_seq must be an integer ...` (error code `command-failed`), so the fix the warning recommends cannot be applied. The only way out is to edit the frontmatter by hand.

Also observed: `issuectl doctor` prints the same text under "Parse warnings" but exits 0, so a scripted check does not notice that the lane order is being ignored.

Expected:
1. `update` may repair exactly this class of problem: when the command sets the offending field to a valid value, the type error on that field must not block it.
2. `doctor` returns a non-zero exit code (or a distinct one) when a scheduling field is ignored because of its type, since the ordering of a lane silently changes.

Reported by jari via agent:portfolio-wrapup.
