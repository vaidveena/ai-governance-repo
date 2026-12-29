# Manage — Risk treatment, monitoring, and response

[Case overview](README.md) · NIST focus: MANAGE 1.1, 1.2, 3.1, 4.1, 4.3.

**Status:** proposed treatments and operational design. No implemented control, measured risk reduction, accepted residual risk, monitoring service, or incident exercise is claimed.

## Risk method and treatment priorities

All likelihoods are provisionally **possible** because a credible path exists in the scenario; no frequency data has been assessed. **Major** impact means material confidentiality, process, or individual harm; **severe** means potentially substantial or difficult-to-reverse harm to people or housing access. These are proposed organizational definitions, not statutory classifications.

Treatment sequence reflects dependencies and potential harm: **A** settles use boundaries and legal requirements; **B** addresses data/access/provider boundaries; **C** establishes output, oversight, and operational evidence. Work may overlap where dependencies permit. All material gaps require treatment before G2; time pressure does not lower requirements. Residual risk remains **unassessed** until implementation and evaluation evidence exists.

## Worked risk register

| ID | Cause → event → potential consequence | Impact / sequence | Proposed treatment | Proposed accountable role | Evidence needed |
| --- | --- | --- | --- | --- | --- |
| R-01 | Ambiguous source/OCR/model error → unsupported document fact → applicant misunderstood or delayed | Severe / C | C-03, C-07: provenance, uncertainty, grounded evaluation and human verification | Business owner, with evaluation/engineering delivery | M-01 to M-03 and M-06 results; corrected failure record |
| R-02 | Uneven document handling → systematic omissions or loaded language → inconsistent applicant treatment | Severe / C | C-03, C-06, C-07: comparable-case evaluation, qualified fallback, feedback and correction | Business owner | M-02/M-07 findings; stakeholder feedback; domain review |
| R-03 | Weak case/record permissions or excess logs → cross-applicant disclosure → personal-information exposure | Severe / B | C-02, C-04, C-08: minimization, enforced isolation, restricted logs/retention | Security lead | Access/revocation/log tests, data-flow and deletion evidence |
| R-04 | Scope creep or persuasive output → scoring/ranking/recommendation → unauthorized influence on housing decisions | Severe / A | C-01, C-07, C-08: explicit prohibition, interface/tool boundary, negative tests and change gate | Business owner | M-05 tests, architecture/tool review, trained-user exercise |
| R-05 | Unverified third-party handling → unapproved reuse, retention, disclosure, or service change → rights/contract/privacy harm | Major / B | C-05, C-08: exact service/terms review, configuration evidence, version/change and exit controls | Procurement lead with required domain findings | Actual terms, settings, regions/subprocessors, assurance and incident/exit evidence |
| R-06 | Automation bias and workload → reviewer accepts a material error → defective information enters human process | Severe / C | C-03, C-06, C-07: evidence access, reviewer capacity, rejection/correction authority | Business owner | M-06 results, workload assessment, review procedure |
| R-07 | Inaccessible or ineffective correction → factual error persists or request is mishandled → unfair process or delay | Major / A, C | C-06, C-08: accessible human route, ownership, escalation and evaluation feedback | Operations owner with business/legal | Tested correction route, service commitments, specialist requirements |
| R-08 | Model/configuration/data changes or incomplete incident handling → earlier evidence no longer applies → uncontrolled recurring failure | Major / C | C-07, C-08: configuration inventory, reassessment, alerts, suspension, recovery and retirement | Operations owner | Change records, monitoring/suspension exercise, rollback and communications plan |

## Control catalog

All eight controls are requirements/designs, not verified implementation.

| Control | Specification location | Expected operational evidence |
| --- | --- | --- |
| C-01: permitted use and authority | [Govern charter and gates](01-govern.md) | Accepted policy, named authority, enforced action/output boundary, training |
| C-02: purpose and minimization | [Map data flow](02-map.md) | Approved fields, verified filtering and retention, actual processing boundaries |
| C-03: factual support and uncertainty | [Map output](02-map.md) and [Measure metrics](03-measure.md) | Source-linked evaluated drafts, conflict/omission handling, reviewer findings |
| C-04: case/record/draft isolation | [Map boundary](02-map.md) | Trusted identity, permission design, negative tests and revocation evidence |
| C-05: third-party assurance | [Govern vendor policy](01-govern.md) | Product-specific terms, configuration and domain findings; change/exit readiness |
| C-06: equitable oversight and recourse | [Map feedback](02-map.md) and [Measure evaluation](03-measure.md) | Comparable-case findings, accessible human correction, reviewer/affected-party feedback |
| C-07: evaluation and release evidence | [Measure protocol](03-measure.md) and [Govern gates](01-govern.md) | Fixed candidate, executed results, independent review, resolved material failures |
| C-08: monitoring, incidents and changes | This document | Named service owner, operational signals, tested containment/recovery, change and retirement records |

## Proposed monitoring and response — C-08

| Signal | Proposed owner and review point | Proposed action |
| --- | --- | --- |
| Suspected cross-case disclosure or unauthorized processing | Security/privacy with operations; immediate intake under staffed runbook | Suspend affected processing and restrict access pending investigation |
| Unsupported fact, material omission, prohibited recommendation or inference | Business/evaluation; review every authorized pilot draft, aggregate weekly | Block that draft, correct/escalate; suspend affected capability for systemic/material issues |
| Repeated or uneven errors/fallbacks across justified slices | Evaluation owner with fair-housing/legal; scheduled review and on credible reports | Investigate scope/coverage, improve treatment, reassess whether use should continue |
| Correction failures, unresolved age, or inaccessible channels | Operations/business; active triage and periodic review | Assign human owner, remedy, escalate potential harm, update evaluation |
| Provider/model/permissions/fields/prompts/terms change | Engineering/procurement/operations; before release/acceptance | Reopen relevant Map/Measure/Manage questions; block unreviewed material change |
| Retention/logging deviation or loss of operational coverage | Privacy/security/operations; each change and agreed review cadence | Contain processing, correct, and verify readiness before resumption |

These are proposed rules requiring owner acceptance, coverage, tooling, and test evidence before operational use. Monitoring after deployment cannot substitute for missing pre-deployment evidence.

## Incident, correction, and communication workflow

1. Provide accessible user/applicant reporting routes and named internal contacts before use.
2. Triage factual, access/privacy, scope, fairness, and service issues without letting another model decide complaint validity.
3. Give authorized security/operations staff a proposed immediate-suspension path; retain only necessary restricted investigation evidence.
4. Determine affected people, records, systems, and potential effects on the human workflow. Legal/privacy decides applicable notification or other duties; this blueprint invents no statutory deadline.
5. Correct information and downstream records where appropriate; communicate through authorized channels in an understandable form and address accessibility needs.
6. Fix and retest the issue, update the register and evaluation set, and require authorized resumption after domain findings.
7. Track recurrence and lessons. No incident or exercise has actually occurred in this scenario.

## Change, exceptions, and retirement

Version the intended use, provider/model, OCR, prompts, input/output schema, permissions, training, evaluation set, and operational configuration. Reassess additions such as recommendation/ranking, new data, new jurisdictions, new vendors, or autonomous communications before considering them. This blueprint does not pre-approve those uses.

Any permitted exception requires an owner, rationale, evidence, compensating treatment, authorized decision, expiry, and review triggers. None exists here; legal or non-waivable requirements cannot be waived.

Retirement must disable tools/connectors and credentials, stop jobs, provide the human fallback, preserve required decision/incident records under an approved schedule, and verify relevant local/provider deletion obligations. Assign ownership and communicate changes to affected users before retirement.
