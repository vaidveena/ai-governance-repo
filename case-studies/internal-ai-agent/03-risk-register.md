# 03 — AI risk register

[Assessment overview](README.md)

## Method

Ratings are qualitative scenario estimates of inherent risk before proposed controls, not measured probabilities. Likelihood: **Possible** means a credible failure path exists but frequency is unknown; **Likely** means repeated exposure is expected under these assumptions, without a numerical probability claim. Impact: **Moderate** means reversible internal disruption; **Major** means material confidentiality, people, or business harm; **Severe** means broad or difficult-to-reverse harm. These definitions would need organizational calibration.

Priority is a proposed treatment order based on impact, exposure, and uncertainty, not an arithmetic score: **P1** blocks internal-data pilot; **P2** requires a treatment and evidence before pilot. All listed risks must be addressed at G2. There is no automatic approval threshold. Residual risk stays **unassessed** until implementation and evaluation evidence exists.

All owners below are hypothetical roles. Evidence status for every row is **open**; no risk acceptance has occurred. Gates, rather than invented calendar dates, define when evidence is due.

| ID | Cause → event → consequence | Likelihood / impact | Priority | Proposed controls | Proposed owner | Evidence due before G2 |
| --- | --- | --- | --- | --- | --- | --- |
| R-01 | Missing permission checks → unauthorized content retrieved or exposed → confidential information disclosed | Possible / Severe | P1 | C-01, C-05, C-07 | Engineering lead | Cross-user, cross-project, permission-revocation, and draft-isolation tests |
| R-02 | Model error or ambiguous sources → unsupported claim, date, or attribution → stakeholder acts on incorrect information | Likely / Major | P1 | C-03, C-06, C-07 | Evaluation lead | Claim-level review results, conflict and abstention tests, reviewer findings |
| R-03 | Malicious source instructions → assistant follows unauthorized directions → disallowed retrieval, action, or disclosure | Possible / Severe | P1 | C-01, C-02, C-06 | Engineering lead | Injection tests covering scope expansion, data extraction, and publication attempts |
| R-04 | Unverified provider handling → prompts retained, reused, or transferred outside approved terms → confidentiality or contractual harm | Possible / Major | P1 | C-04 | Procurement lead | Actual service terms, data-processing agreement, retention settings, regions, and specialist review |
| R-05 | Fluent output and workload pressure → reviewer approves without meaningful checking → errors escape oversight | Likely / Major | P2 | C-03, C-06, C-07 | Business owner | Observed reviewer exercise, correction and escalation behavior, review workload assessment |
| R-06 | Permissions, provider behavior, or model version changes → previously evaluated boundary no longer holds → control failure after release | Possible / Major | P1 | C-02, C-08 | Operations lead | Version inventory, release gate, rollback demonstration, change-review procedure |
| R-07 | Incomplete or uneven records → misleading project status or blame attribution → unfair characterization or poor resource decisions | Likely / Major | P2 | C-03, C-06, C-07 | Business owner | Coverage review, stale/conflicting-source tests, attribution and language review |
| R-08 | Excessive logging or broad log access → sensitive content copied or retained unnecessarily → secondary data exposure | Possible / Major | P1 | C-05, C-08 | Security lead | Approved schema and retention, log access tests, deletion verification |

## Example treatment record: R-02

- **Treatment:** reduce risk with evidence-linked drafts, uncertainty handling, evaluation, and substantive human review.
- **Implementation status:** not implemented for the fictional assistant.
- **Control evidence:** absent. Existing technical experiments illustrate mechanisms only.
- **Dependencies:** representative evaluation cases, reviewer availability, and agreement on what counts as a material claim.
- **Residual risk:** unassessed; no claim that controls reduce likelihood or impact has been made.
- **Acceptance authority:** proposed governance decision owner after specialist recommendations; acceptance would require a separate signed and dated record.
- **Fallback:** retain the existing manual status-update process if evidence remains inadequate.

## Maintenance

Add implementation status, evidence links, residual assessment, named owners, actual due dates, and acceptance expiry when adapting this to a live organization. Reassess after material system, provider, data, intended-use, or incident changes. Preserve previous versions through Git rather than silently overwriting the basis for a decision.
