---
created: 2027-01-01
updated: 2027-01-01
type: bug
status: untriaged
priority: normal
provenance: chat
source_ref: chat:doctor-link-fragment
---

# doctor reports a link with a heading fragment as broken

## Description

`issuectl doctor` reports a relative link with a heading fragment as a broken attachment reference although the linked file exists.

To reproduce with issuectl 0.23.3:

1. Create an issue and add `notes.md` with a heading `## Part one` beside its `item.md`.
2. In the body of `item.md`, write `[plain](notes.md) and [anchored](notes.md#part-one)`.
3. Run `issuectl doctor --json`.

Result: `broken_attachment_refs` contains `{"ref": "notes.md#part-one"}`. The plain link is not reported.

Expected: the fragment is dropped before the file is looked up, so only a missing file is reported. Checking that the heading itself exists is not needed for this.
