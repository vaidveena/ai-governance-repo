# 07 — Deployment decision record

[Assessment overview](README.md)

| Field | Record |
| --- | --- |
| Decision ID | DR-001 |
| Assessment version/date | 0.1 / 29 December 2026 |
| System | Fictional internal project-status drafting assistant |
| Record status | Analyst recommendation in a portfolio simulation; no organizational approval |
| Proposed accountable decision role | Governance decision owner for G2/G3; business owner for G1 |
| Evidence basis | Scenario assumptions and cited documentation; no implemented assistant, vendor review, or executed evaluation |

## Recommendation

**Keep production and internal-data use on hold. Proceed only to a synthetic-data sandbox if G1 conditions are met and the appropriate organizational owner authorizes it.** Do not interpret this recommendation as an authorization to deploy or process real project information.

## Options considered

| Option | Assessment |
| --- | --- |
| Immediate production deployment | Reject at this stage: provider, access, quality, and operational evidence is missing |
| Internal-data pilot now | Defer: G2 evidence requirements remain unmet |
| Synthetic-data sandbox | Recommended next step, conditional on G1 readiness and normal tool approval |
| Continue manual process and stop evaluation | Valid fallback if ownership, provider suitability, value, or control feasibility is inadequate |

## Rationale

The bounded business objective is plausible, and keeping publication outside the assistant reduces the action scope. However, it does not resolve confidentiality, processing, factual reliability, or human-review risks. R-01 through R-08 remain open, all proposed controls are unverified, and residual risks are unassessed. Documentation of a control is not evidence of its effectiveness.

## Conditions for synthetic evaluation

1. Use only fictional, nonsensitive project records and approved sandbox tools.
2. Expose no internal connectors, credentials, real employee information, or publication capability.
3. Identify a sandbox owner and independent reviewer; record candidate and fixture versions.
4. Approve the evaluation protocol and record outputs, failures, limitations, and changes.

## Evidence required for reconsidering internal-data use

- G0 scope approval and confirmed jurisdiction/data requirements.
- Provider processing and contractual evidence reviewed by the relevant specialists.
- Permission, isolation, revocation, and instruction-injection test results.
- Quality, attribution, coverage, and human-review evaluation results with an independently reviewed failure record.
- Log minimization/retention evidence, incident response exercise, suspension and rollback evidence.
- Updated risk register, residual-risk rationale, named owners, and explicit authorization for a limited pilot.

## Risk acceptance and exceptions

No risk is accepted by this record. Any future acceptance must identify the risk, evidence, residual exposure, authorized decision maker, conditions, review date, and expiry where relevant. Legal or non-waivable obligations cannot be overridden through an exception.

## Reassessment triggers

New evidence or incidents; model/provider changes; new tools or connectors; increased permissions; material prompt or retrieval changes; different user population, data, geography, or intended use; or failed monitoring signals. The next review occurs when a gate submission is ready or a trigger occurs. A recurring review schedule must be assigned before any live pilot.

**Approval/signature:** not applicable — simulation. A real decision record would retain the authorized approver and date.
