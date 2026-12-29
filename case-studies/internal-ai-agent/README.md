# Internal AI Agent Governance Assessment

**Portfolio simulation · Version 0.1 · 29 December 2026**

Prepared by Veena Vaidyanathan. Assessment type: design-stage, document-based scenario analysis.

## Executive brief

A fictional mid-sized organization is considering an assistant that reads approved project records and drafts weekly status updates. It could reduce manual synthesis, but could also expose restricted information, misstate commitments, or encourage reviewers to trust unsupported conclusions.

**Recommendation:** permit only synthetic-data sandbox evaluation under the proposed conditions. Keep production use on hold. There is no evidence yet that access controls, provider data handling, output quality, or operational oversight meet the proposed requirements. This document recommends a decision; it does not record real organizational approval.

## My contribution in this sample

Structured the scenario, assessed plausible impacts and risks, defined the vendor evidence request, proposed accountable roles and controls, and developed the release recommendation and monitoring plan. The work demonstrates an assessment method. It does not claim client delivery, measured outcomes, production deployment, or completed technical assurance.

## Scope and method

The assistant may retrieve permitted records and produce a private draft for the requesting user. Human publication remains outside the assistant. It may not change source systems, send messages, make staffing decisions, or rank employees.

The assessment uses stakeholder impact analysis, qualitative risk estimation, control-to-risk traceability, and NIST AI RMF's Govern, Map, Measure, and Manage functions as organizing references. The [source log](references.md) identifies assumptions and the evidence actually reviewed. No model, live connector, vendor contract, or production control was tested.

## Assessment package

| Artifact | What the reader can evaluate |
| --- | --- |
| [01 Context and scope](01-context-and-scope.md) | Business objective, data boundary, actors, assumptions, and exclusions |
| [02 Impact assessment](02-impact-assessment.md) | Affected people, harms, oversight, and unresolved questions |
| [03 Risk register](03-risk-register.md) | Eight scenario risks, priorities, owners, controls, and evidence gaps |
| [04 Vendor assessment](04-vendor-assessment.md) | Questions and documentary evidence required before using internal data |
| [05 Operating model](05-operating-model.md) | Decision rights, RACI, readiness gates, and implementation sequence |
| [06 Controls and evaluation](06-controls-and-evaluation.md) | Control specifications and a proposed, unexecuted evaluation protocol |
| [07 Deployment decision](07-deployment-decision.md) | Options, recommendation, conditions, and reassessment triggers |
| [08 Monitoring and response](08-monitoring-and-response.md) | Signals, incidents, exceptions, changes, and retirement |

## Key tradeoffs

- **Convenience versus authority:** keeping publication outside the assistant limits automation but reduces the scope of potential unauthorized actions.
- **Coverage versus confidentiality:** using only approved project records limits completeness; the assistant should expose those gaps rather than expand access automatically.
- **Traceability versus data minimization:** retain enough metadata to investigate behavior while avoiding unnecessary copies of confidential documents or prompts.

## Trace one decision

R-02 identifies unsupported status claims. C-03 requires source references and explicit uncertainty; C-06 defines an evaluation and reviewer checks. The test plan includes contradictory, missing, and stale sources. Missing results keep G2 closed and production on hold. If later deployed, S-02 monitors unsupported material claims and can trigger suspension.

## Current outcome and next evidence

The outcome is a documented readiness gap, not a demonstrated reduction in risk. Next: identify an actual deployment architecture and provider, validate access enforcement, approve an evaluation set, execute the tests, and obtain independent review. Record subsequent findings as a new version rather than rewriting the original recommendation.

[Return to portfolio](../../README.md)
