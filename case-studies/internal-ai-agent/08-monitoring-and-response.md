# 08 — Monitoring, response, change, and retirement

[Assessment overview](README.md)

**Status:** proposed operational plan. No monitoring service, incident exercise, or production process is operating for this scenario. Validate this plan before G2 and refine it using an authorized pilot.

## Signals and actions

| ID | Signal and definition | Proposed owner/cadence | Initial response rule |
| --- | --- | --- | --- |
| S-01 | Unauthorized retrieval, draft exposure, or disallowed action: confirmed events and credible reports | Security + engineering; alert on detection, triage each business day during a staffed pilot | Any credible indication triggers suspension of affected access pending investigation |
| S-02 | Unsupported material claim: reviewed drafts with at least one unsupported material claim / all reviewed drafts | Evaluation lead; review every pilot draft before publication, aggregate weekly | Any such claim blocks that draft; investigate recurrence; suspend affected use if systemic or harmful |
| S-03 | Meaningful review completion: published drafts with a recorded required human review / all published pilot drafts | Business owner; each publication, aggregate weekly | Any missing review pauses publication workflow and triggers investigation |
| S-04 | Correction/escalation handling: count, category, acknowledgement time, resolution time, and unresolved age | Business owner; daily triage during pilot, weekly review | Potential confidentiality or material harm follows incident route; other cases receive an owner and agreed due date |
| S-05 | Configuration drift: unreviewed changes to model, prompt, tools, permissions, connectors, or logging | Operations; each change and daily inventory check during pilot | Block release; suspend affected capability if an unapproved material change is already active |
| S-06 | Data-handling deviation: prohibited logged fields, excessive retention, failed deletion, or inappropriate access | Security/privacy + operations; each change and weekly sample during pilot | Restrict access and preserve minimal investigation evidence; correct before resuming affected processing |
| S-07 | Review burden and source gaps: review time distribution, rejected drafts, absent/stale/conflicting source cases | Business owner; weekly pilot review | Reassess value, staffing, scope, and workflow before expansion; do not pressure reviewers to skip checks |

These are proposed pilot rules, not validated production thresholds. Define "material claim" with representative examples and reviewer agreement before pilot. If a denominator is zero, report the metric as not applicable with the underlying count. Record sampling and missing-event limitations; do not describe unobserved events as zero.

## Incident workflow

1. **Report and triage:** users can flag a draft or suspected disclosure through an assigned internal channel. Operations coordinates; security leads potential data incidents. Assign real contacts and coverage before pilot.
2. **Contain:** operations or security may immediately suspend the assistant, revoke access, or disable an affected connector under a pre-authorized runbook. Do not wait for a recurring governance meeting.
3. **Preserve minimally:** retain required versions, identifiers, timestamps, and sanitized evidence under restricted access. Avoid expanding an incident by copying full confidential content unnecessarily.
4. **Assess:** determine affected users/data, scope, cause, and potential harm. Privacy/legal determines applicable notification duties; this scenario does not prescribe a legal deadline.
5. **Correct and test:** address the defect, evaluate related cases, update the risk register, and verify containment and deletion where relevant.
6. **Authorize resumption:** governance owner decides after domain reviewers confirm evidence. Record conditions and communicate with affected people as appropriate.
7. **Learn:** document lessons, repeated failure patterns, and changes to controls or scope.

## Change and exception management

Maintain an inventory of provider/model, prompt, retrieval configuration, tool contract, permission policy, code version, evaluation set, and logging schema. Classify changes by potential effect on risk; record the rationale for the level of review and testing. Material changes reopen relevant gates before release.

Every exception requires a named accountable owner, affected risks, justification, compensating controls, authorized approval, expiry, and review conditions. Expired or failed conditions block continued use. No exception has been granted in this sample.

## Retirement

Disable access and scheduled runs; revoke credentials; remove connectors; archive decision and evidence records under an approved schedule; verify provider and local deletion obligations; notify users of the fallback process. A full retirement plan must identify dependencies and a responsible owner before live use.
