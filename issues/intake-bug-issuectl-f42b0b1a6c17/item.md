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

<!-- intakectl:analysis:start job:c0474191-0ca0-4a17-84b1-e8c54507079b generation:0 -->
## Triage analysis

**Model-generated analysis — openai-codex/gpt-6-luna (medium).**

**Verdict: confirmed; actionable bug.** The current code supports both reported behaviors. `parser.rs` deliberately leaves a malformed `lane_seq` in `Issue.extra` and adds a warning. `update_issue_under_lock` in `mutate/update.rs` parses the existing issue and returns `MutateError::Corrupt` whenever *any* parser warning exists, before it applies the requested patch. Consequently, setting `--lane-seq` cannot overwrite the malformed value that caused the warning. The warning's own suggested repair command therefore fails for this case.

The doctor behavior follows a separate policy path: `doctor/checks.rs` records this parser message as a soft parse finding, while `doctor/core.rs::blockers_for` makes only hard parse errors critical. The read-only doctor exit decision is nonzero only when critical blockers exist, so it prints the warning but exits successfully. That is consistent with the general rule that soft/legacy parse warnings do not make a repository unhealthy, but it is a poor fit for this particular warning: `lane_seq` is ignored in scheduling, so the resulting order can differ from the operator's apparent configuration.

**Fix sketch (not implemented here):** narrowly allow `update` to repair a malformed `lane_seq` when the request explicitly sets or clears that same field, while continuing to reject unrelated parse warnings and preserving the existing validation, locking, and version-token behavior. Add a regression test proving the malformed value is replaced and the post-update issue parses cleanly; also test that an unrelated update still refuses to proceed. For doctor, classify this specific warning as an exit-affecting finding (without turning every soft parse warning into a failure), and pin the read-only exit behavior in a test. Decide explicitly whether `doctor --fix` should report it as unresolved or offer a safe coercion; the current request only establishes the read-only health-check expectation.

**Impact:** a typo in a scheduling field silently removes its intended tie-break ordering, and the prescribed CLI repair is unavailable; users must hand-edit YAML. Scripted health checks also treat the repository as healthy despite the ignored scheduling value. The report is sufficiently specific and reproducible to fix; no additional information is needed before scheduling.
<!-- intakectl:analysis:end job:c0474191-0ca0-4a17-84b1-e8c54507079b generation:0 -->
