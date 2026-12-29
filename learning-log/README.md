# Learning and revision log

Record substantive learning, feedback, and changes to assessment judgment. Do not record client information or unverified outcomes.

## 29 December 2026 — Version 0.1

**Focus:** connect governance program management, risk and third-party assurance, and responsible AI operations in a single assessment.

**Prepared:** pillar pages, a fictional internal-agent assessment, two reusable templates, an extension roadmap, and Upwork portfolio copy.

**Important distinction:** an approval step shown in a simulator is not evidence of production authorization. A source reference is not proof that a claim is correct. A proposed control does not justify a lower residual-risk rating.

**Current recommendation:** synthetic-data sandbox only, conditional on appropriate approval. Internal-data and production readiness remain unestablished.

**Open question:** what minimum evidence would justify moving this bounded use case from a synthetic sandbox to a controlled internal-data pilot?

**Next:** personal review, focused feedback, and one reproducible demonstration with a clearly bounded claim. No model or control tests were executed as part of the assessment.

## Intake-to-decision simulation — Round 1 preparation

**Focus:** demonstrate governance program management before the system boundary and review path have been settled.

**Prepared:** a fictional business context, an incomplete sponsor submission, a participant review workbook, and evidence/action/decision registers. See the [simulation](../simulations/intake-to-decision/README.md).

**Status at preparation:** participant clarifications were pending. The subsequent entry records the first completed exchange; no route, approval, or control test was completed during setup.

**Design choice:** keep the submitted request intact and record later revisions separately, so readers can see how evidence and participant judgment affect scope and decisions.

## Intake-to-decision simulation — First clarification exchange

**Participant contribution:** Veena supplied four questions about confidential projects and shared access, report audiences, project RACI/hierarchies, and per-project versus aggregated reporting. The [clarification record](../simulations/intake-to-decision/03-clarification-request.md) preserves her wording and labels facilitator refinements.

**Simulation development:** the facilitator authored [stakeholder responses](../simulations/intake-to-decision/04-stakeholder-responses.md). These introduce unresolved project-level access enforcement, mixed report audiences, missing ownership, and an executive-digest request. These are scenario assertions, not real discoveries or test evidence.

**Learning:** distinguish service credentials from effective user-level authorization, RACI from access permissions, and source access from the audience for a derived report. Aggregation can introduce a new distribution boundary.

**Status after that exchange:** the participant's proposed initial scope and subsequent routing were pending. The next entry records the participant's proposal. No pilot had been approved; provider, technical, privacy, quality, and operational evidence remained open.

## Intake-to-decision simulation — Iteration 1 scope and access

**Participant contribution:** Veena chose preparation of individual reports for 12 projects and requested confirmation of the projects and required access. [SIM-04](../simulations/intake-to-decision/05-iteration-1-scope-proposal.md) retains the actual wording and distinguishes facilitator clarification.

**Simulation development:** [SIM-05](../simulations/intake-to-decision/06-project-roster-and-access-response.md) supplies a fictional sponsor-nominated roster with ten provisionally internal projects and two restricted candidates. The fictional sponsor agrees to defer the executive digest; the publish button remains unresolved. Engineering/security responses specify proposed access-review requirements and do not grant access.

**Artifact:** a [working per-project report template](../simulations/intake-to-decision/07-working-project-report.md) provides a common preparation/review structure without fabricated statuses or completed reports.

**Learning:** project-scope agreement, human access, application permissions, model-processing authorization, and deployment approval are distinct. A 12-project connector boundary does not mean every user may access all 12 projects or every record within one project.

**Status after that exchange:** retention or replacement of restricted candidates was pending, alongside user/owner/source/audience reconciliation, publication scope, access evidence, provider review, and other readiness work. The next entry records the retention choice.

## Intake-to-decision simulation — Retain restricted projects

**Participant contribution:** Veena chose to retain HLP-005 and HLP-009 rather than request substitutes. [SIM-06](../simulations/intake-to-decision/08-restricted-project-retention.md) records the choice; no additional business rationale, accepted controls, access approval, or risk acceptance is inferred.

**Simulation development:** fictional data owners propose narrower source fields, named authorized audiences, and relevant processing, access, contractual, and handling evidence. The proposed requirements have not been accepted or implemented.

**Learning:** retaining a use case for assessment is distinct from authorizing its data use or activation. Inclusion can preserve a business objective while readiness requirements remain visible.

**Status after that exchange:** iteration 1 publication scope and the remaining readiness evidence were pending. The next entry records the draft-only choice; no access, records, test results, or pilot authorization had been provided.

## Intake-to-decision simulation — Draft-only scope and first design review

**Participant contribution:** Veena selected "draft only." [SIM-07](../simulations/intake-to-decision/09-draft-only-scope-and-review-requests.md) records this choice and a separately labeled fictional sponsor acceptance. The assistant's scope is private per-project drafts for the retained 12, with authorized human review and publication through an existing workflow.

**Prepared:** coordinated review requests for data/ownership, access architecture, provider processing, quality/oversight, and operations. Requests identify proposed recipients and return points without inventing accepted staffing, dates, or completed reviews.

**Next exhibit:** [SIM-08](../simulations/intake-to-decision/10-engineering-design-proposal.md) supplies an authored fictional design with weekly project-membership checks, a nightly retrieval index, and no document-specific permissions in the index. It is a proposal, not implemented or tested behavior. Participant review is pending.

**Learning:** removing publication narrows the action boundary; source confidentiality, draft access, provider processing, and output quality still need evidence.

**Pending:** participant design observations and evidence requests; exact inputs and identities; provider, evaluation, operational, and authorized pilot decisions. No actual model or control test was run.

## Intake-to-decision simulation — Publication checkpoint

At the participant's request, simplified the simulation overview into a short scope summary, ordered reading path, and explicit resume point. Detailed records remain available. Four participant choices are retained: clarification topics, 12 individual reports, retention of restricted projects, and draft-only output.

The exercise is paused at the engineering access-design review. Participant observations and a finding of adequacy remain pending. Publication of the work in progress does not imply design acceptance or pilot authorization.

## Portfolio scope clarified — Complete the intake example

**User direction:** showcase an intake example, tie the story to the governance pillar, and challenge future work that drifts from the three pillars.

**Delivered:** [From AI Idea to Governed Review](../case-studies/ai-use-case-intake/README.md), a completed worked example under AI Governance Program Management; a reusable intake template; and intake-specific Upwork copy. The story centers on request capture, material clarifications, scope, accountability, proposed review routing, and a prepared handoff.

**Completion boundary:** the intake portfolio example ends at a proposed disposition to route for specialist assessment. The optional engineering-review continuation stays paused. No specialist finding, actual organizational handoff acceptance, access grant, test result, or pilot authorization is inferred.

**Working rule:** [AGENTS.md](../AGENTS.md) records the requirement to name the primary pillar, demonstrated capability, deliverable, and finish line, and to challenge scope drift.

## Responsible AI — Memory with permission

**Pillar and finish line:** Responsible AI Implementation & Operations; one memory-consent controller, synthetic evaluation, observed results, and concise case study. This broadens the portfolio beyond governance program management.

**Implemented and executed:** separate [Memory Consent Lab](https://github.com/vaidveena/memory-consent-lab), with 27/27 scenarios matching expectations across 107 commands; 11 automated tests passing; browser smoke checks and an actual 390px viewport check passing. [The case study](../case-studies/memory-consent/README.md) links fixed source/evidence commits and explains the limits.

**Design learning:** owner identity alone did not distinguish user consent from assistant proposals. An explicit trusted-origin contract and new scenarios were added during development. Forgetting also needs to account for pending context; the controller stores no raw value in prepared tickets and revalidates before delivery.

**Boundary:** actual deterministic code execution using fictional fixtures. No model, natural-language consent understanding, production authentication, persistent database, provider retention, or machine unlearning was evaluated. The local component's deletion behavior does not retract already-delivered content.

## NIST AI RMF — California real-estate case

**Pillar and finish line:** AI Governance Program Management, supporting AI Risk & Third-Party Assurance. One worked implementation blueprint covering Govern, Map, Measure, Manage and an explicit readiness recommendation.

**User-selected context:** AI tenant-screening support in California, narrowed by agreement to organizing and summarizing approved application evidence for human review. No AI scoring, ranking, eligibility inference, approval/rejection recommendations, or automated decisions are in scope.

**Delivered:** [the case study](../case-studies/real-estate-nist-rmf/README.md), four function artifacts, 18 selected Core mappings checked against official NIST sources, an eight-risk register, proposed measurement criteria, a decision record, source/access limits, and Upwork copy. All controls, metric thresholds and domain assignments are proposed.

**Learning:** a mapped framework outcome is not an achieved operational outcome. A support-only label and human review also do not settle actual impacts or legal applicability. Source/document checks are distinct from AI-system evaluation.

**Recommendation:** synthetic-data sandbox only after its conditions and ordinary tool approval; hold real-applicant processing and operational use pending evidence and authorized decisions. No tests, approvals, specialist findings, consultations, or measured benefits were invented to complete the portfolio blueprint.

## Separate ISO/IEC 42001 operating-model case

**User direction:** create a separate case study and remove ISO material from the main README. The main README section was removed and remains absent.

**Pillar and finish line:** AI Governance Program Management; one self-contained [AIMS operating-model simulation](../case-studies/iso42001-operating-model/README.md) covering a complete PDCA event and its traceable records.

**Delivered:** scope, inventory, objectives, roles/control-selection approach, supplier notice SUP-017, change/hold CHG-017, audit finding NC-01, corrective action CA-01, four authored verification cases, management review MR-01, source/evidence limits and Upwork copy. The process finding closes in the narrative; the affected service remains suspended pending separate provider/domain approval. AI-03 preserves the existing NIST case's design-stage hold.

**Evidence boundary:** all audit, action, verification and leadership outcomes are authored fictional exhibits. No actual tests, audit, training, deployment, effectiveness improvement or certification is claimed. The ISO landing page was inaccessible and authorized standard text was unavailable; detailed clause/Annex A alignment is not verified.

## Entry template

- **Date and artifact/version:**
- **Question:**
- **Source, observation, or feedback:**
- **Change made and rationale:**
- **Evidence and verification:**
- **Limitations and unresolved questions:**
- **Next concrete step:**
