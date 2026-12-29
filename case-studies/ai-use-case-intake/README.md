# From AI idea to governed review

## Designing an AI use-case intake process

**Primary pillar: AI Governance Program Management**

**Status: completed worked intake example.** The organization and stakeholders are fictional. Specialist assessments, access grants, and deployment approvals have not occurred.

**Audience:** prospective clients and hiring managers evaluating practical AI governance program-management capabilities.

## Project description

**Turn an informal AI request into a scoped, accountable review—with clear ownership, evidence gaps, and a documented next step.**

This project demonstrates **AI Governance Program Management** through a fictional project-reporting assistant. It shows how to capture a business request, ask material clarifying questions, define the initial scope, establish decision rights, identify required reviewers and evidence, and prepare an assessment handoff.

The completed deliverable is a worked intake example supported by a reusable template and decision records. Specialist assessments and deployment approval are subsequent stages, outside this example's completion boundary.

## Business context

Harborline Software is a fictional 650-person company with existing security and procurement processes but no consistently used AI-specific intake. Its PMO wants an assistant to draft status reports, publish updates, and eventually produce a leadership digest. The sponsor requests a 12-user, four-week pilot starting in 10 business days and estimates a 50% reduction in preparation time. The timeline and benefit are requests and hypotheses, not commitments or measured outcomes.

## Governance challenge

The request cannot be routed effectively while its data, users, actions, audiences, and accountable owners remain ambiguous. The intake must establish which decisions are needed and who should make them. It should make material gaps visible without requiring the intake coordinator to perform every specialist assessment.

## The intake process

```mermaid
flowchart LR
    A[Receive business request] --> B[Clarify material questions]
    B --> C[Define initial scope]
    C --> D[Identify reviewers and evidence gaps]
    D --> E[Document intake disposition]
    E -. Next phase .-> F[Specialist assessment and pilot decision]
```

## Worked example: AIG-001

| Intake field | Recorded position after clarification |
| --- | --- |
| Business purpose | Help PMs prepare weekly project-status reports; value to be measured later |
| Business sponsor | Maya Chen, fictional PMO director |
| Technical lead | Leo Patel, fictional engineering lead |
| Project set | HLP-001 through HLP-012; see the [nominated roster](../../simulations/intake-to-decision/06-project-roster-and-access-response.md) |
| Sensitive uses | HLP-005 customer-confidential rollout and HLP-009 security-remediation program retained for additional assessment |
| Proposed inputs | Project-tracker records and notes; exact records, fields, permissions, and processing suitability remain open |
| Agreed capability | Private, individual project-report drafts for authorized human review |
| Human responsibility | Authorized PM verifies the draft and publishes through the existing approved workflow |
| Deferred capabilities | Integrated publish button, scheduled publication, leadership digest, and expansion beyond 12 projects |
| Audience/access | Project-specific; named users, reviewers, audiences, and effective permissions need owner reconciliation |
| Provider | Enterprise AI workspace reported; exact service, configuration, terms, retention, and processing locations unverified |
| Requested schedule | Sponsor's 10-business-day pilot target; no delivery commitment or start approval |
| Intake disposition | Proposed handoff for specialist assessment; no permission to process internal records or start a pilot |

## What the program manager did

Veena's four questions examined project confidentiality and shared access, report audiences, project RACI/ownership, and per-project versus aggregated reporting. The answers exposed different data and distribution boundaries and incomplete accountability.

She then chose to focus the first iteration on 12 individual reports, retain both restricted projects for assessment, and make the assistant draft-only. The fictional sponsor accepted the narrowed business scope. The [decision log](../../simulations/intake-to-decision/registers/decision-log.md) preserves the four participant choices and distinguishes them from fictional stakeholder statements and facilitator proposals.

| Governance mechanism | How it appears in the example |
| --- | --- |
| Intake and inventory | AIG-001 records purpose, sponsor, intended users, actions, data, dependencies, and open fields |
| Scope and change control | Individual drafts are separated from aggregation and publication; deferred capabilities require reassessment |
| Accountability and decision rights | The coordinator prepares the review; functional owners assess their domains; a designated authority decides pilot readiness |
| Review routing | The handoff below connects material questions to proposed reviewers and required evidence |
| Evidence and decision traceability | Original submission, questions, responses, scope choices, gaps, and next steps remain linked |
| Readiness gates | Agreeing scope does not authorize access or deployment; those decisions require later evidence |

## Handoff and authority

These routes and assignments are proposed within the worked example. No messages, staffing commitments, specialist sign-offs, or approvals are claimed.

| Review workstream | Proposed contributors | Required next evidence |
| --- | --- | --- |
| Data and ownership | Maya, project sponsors, relevant data owners | Exact record/field scope; classifications; named preparers, reviewers, and audiences |
| Security and architecture | Leo, Priya/security, IT, data owners | User/record permission design, draft isolation, revocation, logging, and validation plan |
| Provider and processing | Jordan/procurement, Elena/privacy-legal, engineering/security | Exact service/data flow, contractual scope, retention, locations, and relevant specialist findings |
| Quality and human oversight | Maya, PM reviewers, evaluation owner to identify | Accepted report requirements, evaluation plan, meaningful review process, and benefit measurement definitions |
| Operations | Sam/operations, business and technical owners | Accepted service ownership, correction/incident route, monitoring, suspension, and support arrangements |

The governance coordinator tracks the handoff and escalates blocked decisions. Data/access owners and established IT processes authorize permissions; relevant specialists make domain findings. Alex, the fictional COO delegate, is the proposed pilot decision owner after the required reviews. A project-management role alone does not confer those authorities.

## Intake outcome

> **Proposed disposition: route the scoped 12-project, draft-only use case for specialist assessment. Keep internal-data use and pilot activation pending the required evidence and authorized decision.**

The tangible outcome is a reviewable intake package: one defined use case, an explicit capability boundary, retained sensitive projects with visible review needs, proposed review routes, and a record of what remains unresolved. There is no claim of reduced risk, faster approvals, time savings, completed technical assurance, or client delivery.

For this portfolio piece, the endpoint is the prepared intake handoff. The engineering design review and later deployment decision belong to an optional follow-on exercise. Completing those stages is not required to showcase the intake process.

## Supporting artifacts and reuse

- [Original intake](../../simulations/intake-to-decision/01-intake-submission.md) and [participant questions](../../simulations/intake-to-decision/03-clarification-request.md).
- [Agreed draft-only scope and detailed review requests](../../simulations/intake-to-decision/09-draft-only-scope-and-review-requests.md).
- [Evidence register](../../simulations/intake-to-decision/registers/evidence-register.md) and [action log](../../simulations/intake-to-decision/registers/action-log.md).
- [Reusable intake and triage template](../../templates/ai-use-case-intake.md).
- [Optional extended simulation](../../simulations/intake-to-decision/README.md), paused at engineering review.

Developed collaboratively with AI assistance. Participant questions and choices are retained separately from authored fictional responses. A live engagement would validate the organization's actual authority, policies, facts, and commitments.

[Return to portfolio](../../README.md)
