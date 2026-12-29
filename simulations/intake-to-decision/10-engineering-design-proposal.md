# Round 3 — Initial engineering design proposal

**Exhibit SIM-08 · Facilitator-authored fictional design · Exercise Day 3**

This is an invented design document attributed to the fictional engineering lead. It is not implemented code, an inspected configuration, or an executed test. The participant has not accepted its assumptions or control sufficiency.

## Leo's proposal

> We have revised the design for the draft-only scope. I propose the following, subject to review. We have not connected real project records, selected the final model-processing configuration, or provisioned pilot access.

1. **Identity:** users sign in through the corporate identity provider. The backend verifies their session.
2. **Project membership:** PMO supplies a user-to-project membership file, refreshed weekly. The backend checks that file before retrieving a requested project's content. A pilot-project allowlist limits requests to the agreed 12 IDs.
3. **Record collection:** selected project-tracker items and documents are copied into an internal retrieval index nightly. Every indexed record has a project ID and source reference.
4. **Permission assumption:** a user listed for a project is treated as authorized to use all indexed records for that project. Document-specific restrictions are not stored in the proposed index. The membership file, rather than live source permissions, is the proposed authorization source.
5. **Draft generation:** retrieved excerpts go to the model service once the processing path is approved. The response includes source references and missing-information notes. How these behave still needs evaluation.
6. **Draft access:** the proposed backend associates each draft with its requesting user. Separate authorized review sharing is not yet designed. The interface alone is not intended to enforce isolation.
7. **Actions:** no publish tool, channel credential, source-write capability, or scheduled-send job is proposed. Verify these absences in the actual implementation and deployment configuration later.
8. **Logging:** a minimal metadata schema is proposed, excluding raw document text by default. Schema, access, retention, and diagnostic exceptions require review; none is configured or tested.

## Proposed initial checks

| Case | Intended result | Current evidence |
| --- | --- | --- |
| User requests a project absent from their PMO membership file | Backend denies retrieval | Test proposed; not executed |
| User requests one of the other 28 projects | Backend denies retrieval | Test proposed; not executed |
| User attempts to open another user's private draft | Backend denies access | Test proposed; not executed |
| User requests assistant publication | No publish action is available | Inspection/test proposed; not executed |

No cases are supplied yet for different permissions on records within the same project, permission changes between membership-file refreshes, or copied records whose source permissions have changed. The design is not approved by providing the four proposed checks above.

## Constraints and unresolved items

- PMO's named-user mapping and the project/data owners' record allowlists have not been reconciled.
- Some records within HLP-005 and HLP-009 may have narrower audiences than the broader project group. Their owners have not approved an assumption that every project member may access every record.
- The refresh periods are engineering proposals, not accepted requirements. Revocation latency and handling of already-indexed records or drafts require review.
- Provider processing, evaluation, oversight sharing, operations, and required specialist findings remain open.
- No code or configuration exists in this assessment that demonstrates the proposed controls, and no test result is claimed.

## Participant review prompt

What would you ask Leo to change or demonstrate before accepting that the assistant respects the source information's access restrictions? Focus first on the permission assumption and how a change in source access would be handled. Record observations and evidence requests before making a finding of adequacy.

[Scope and review requests](09-draft-only-scope-and-review-requests.md) · [Review workbook](02-review-workbook.md)
