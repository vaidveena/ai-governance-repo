# Selected NIST AI RMF 1.0 Core mapping

[Case overview](README.md)

**Baseline:** NIST AI RMF 1.0 (2023). Selected outcome IDs and descriptions were checked against NIST's [Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) and [official Playbook JSON](https://airc.nist.gov/docs/playbook.json). The [source-verification record](source-verification.json) retains the selected official descriptions. Descriptions below are abbreviated paraphrases.

This is a tailored mapping of **18 selected outcomes** across all four functions. It is not a full Core applicability review, implementation score, checklist certification, or finding that an outcome is achieved. Nonselected outcomes have not been declared inapplicable; a real program must review the full framework and document tailoring, resource decisions, and gaps.

## Govern

| Outcome | Focus | Blueprint artifact | Proposed accountable role | Operating evidence still needed |
| --- | --- | --- | --- | --- |
| GOVERN 1.1 | Understand, manage and document relevant legal/regulatory requirements | [Applicability register](01-govern.md) | Executive owner with legal/privacy findings | Qualified applicability analysis, operative requirements, implementation and acceptance evidence |
| GOVERN 2.1 | Clear risk-management roles and communication | [Decision rights and forum](01-govern.md) | Executive owner; governance manager coordinates | Named identities, accepted responsibilities, delegation, communication and follow-through records |
| GOVERN 2.3 | Executive responsibility for AI risk decisions | [Readiness gates](01-govern.md) and [decision record](06-readiness-decision.md) | Executive risk owner | Actual authority and resourcing; signed stage decisions and documented risk accountability |
| GOVERN 6.1 | Policies for AI risks associated with third parties and rights | [Third-party policy](01-govern.md) | Procurement lead with domain owners | Approved policies/terms, exact service evidence, rights/processing findings and operational controls |

**State:** organizational design documented; acceptance, implementation, and effectiveness evidence absent.

## Map

| Outcome | Focus | Blueprint artifact | Proposed accountable role | Operating evidence still needed |
| --- | --- | --- | --- | --- |
| MAP 1.1 | Intended use, context, users, impacts and limitations | [Task, context and impacts](02-map.md) | Business owner | Validated use/data/jurisdictions, stakeholder needs and requirements |
| MAP 2.1 | Define specific task and implementation methods | [Task and data flow](02-map.md) | Engineering lead with business owner | Actual OCR/model/integration architecture, configuration and verified capability boundaries |
| MAP 5.1 | Document likelihood and magnitude of identified impacts using relevant evidence | [Impact map](02-map.md) and [provisional risk register](04-manage.md) | Business owner with domain reviewers | Context evidence, stakeholder/external feedback, calibrated estimates and explicit uncertainty |
| MAP 5.2 | Regular engagement and integration of feedback | [Applicant feedback and consultation plan](02-map.md) | Business owner | Accessible engagement, responsible personnel, actual feedback and resulting changes |

**State:** assumptions, impact hypotheses and provisional qualitative estimates documented; real context validation and consultation absent.

## Measure

| Outcome | Focus | Blueprint artifact | Proposed accountable role | Operating evidence still needed |
| --- | --- | --- | --- | --- |
| MEASURE 1.1 | Select risk measurement methods/metrics and document unmeasured characteristics | [Protocol, metrics and limits](03-measure.md) | Evaluation owner | Accepted methods, justified coverage, actual executions, and documented unmeasured risks |
| MEASURE 2.5 | Demonstrate validity/reliability and document generalization limits | [Factual/coverage/source metrics](03-measure.md) | Evaluation owner | Fixed candidate, reviewed ground truth, results and limitations; no validity finding exists now |
| MEASURE 2.10 | Examine/document privacy risks identified during Map | [Data boundaries](02-map.md) and [privacy evidence](03-measure.md) | Privacy lead | Actual processing assessment, permission/log/retention tests and provider findings |
| MEASURE 2.11 | Evaluate/document fairness and bias identified during Map | [Comparable-case and feedback design](03-measure.md) | Evaluation owner with fair-housing/legal | Justified evaluation populations/slices, execution/results, stakeholder input and appropriate interpretation |
| MEASURE 3.3 | Integrate problem reporting and appeals into evaluation | [Recourse](02-map.md), [M-08](03-measure.md) and [response workflow](04-manage.md) | Business/operations owner | Working accessible channels, case handling, metrics, and evidence that feedback updates evaluation |

**State:** evaluation and review requirements specified; no model, privacy, fairness, reviewer, or operational tests executed. Proposed metrics do not satisfy these outcomes by themselves.

## Manage

| Outcome | Focus | Blueprint artifact | Proposed accountable role | Operating evidence still needed |
| --- | --- | --- | --- | --- |
| MANAGE 1.1 | Determine whether objectives are met and whether development/deployment should proceed | [Readiness recommendation](06-readiness-decision.md) | Executive risk owner | Domain evidence and actual authorized decision; the blueprint records only an analyst recommendation |
| MANAGE 1.2 | Prioritize treatment based on impact, likelihood, and resources/methods | [Risk register and treatment sequence](04-manage.md) | Business owner with executive oversight | Calibrated prioritization, accepted resources/owners, treatment evidence and residual-risk decisions |
| MANAGE 3.1 | Monitor third-party risks/benefits and apply documented controls | [Provider policy](01-govern.md) and [change monitoring](04-manage.md) | Procurement/operations owners | Implemented review/alert process, current terms/settings, change findings and control evidence |
| MANAGE 4.1 | Implement post-deployment monitoring, feedback/appeals, incident, change, recovery and retirement plans | [Operations and retirement design](04-manage.md) | Operations owner | Implemented and exercised processes; no post-deployment system exists here |
| MANAGE 4.3 | Communicate, track, respond to and recover from incidents/errors | [Incident/correction/communication workflow](04-manage.md) | Operations owner with security/privacy/legal | Accepted contacts/coverage, practiced response, appropriate communications and recovery records |

**State:** recommended treatments and procedures documented; implementation, operations, measured effectiveness and authorized acceptance absent.

## Interpretation

The blueprint implements a **worked approach to applying the framework in documentation**. It does not claim an operating organization has achieved the mapped outcomes. Govern continues across Map, Measure and Manage; new evidence or changes reopen the relevant questions. The [readiness record](06-readiness-decision.md) makes that distinction actionable by holding real-data and operational use pending evidence.
