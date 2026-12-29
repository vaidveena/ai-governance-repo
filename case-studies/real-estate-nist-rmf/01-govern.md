# Govern — Authority, rules, and evidence gates

[Case overview](README.md) · NIST focus: GOVERN 1.1, 2.1, 2.3, 6.1.

**Status:** proposed organizational design. Roles and policies below are fictional; no specialist clearance, risk acceptance, or deployment authorization exists.

## Charter and permitted use — C-01

The program's purpose is to establish whether a narrowly scoped evidence-organizing assistant can be used responsibly in a California rental-application workflow. Business value is a hypothesis to test alongside review effort and applicant impacts.

Permitted output is a private, source-cited draft of approved document facts and explicit uncertainty. Prohibit applicant scoring/ranking, eligibility determinations, quality labels, protected-trait inference, approval/rejection recommendations, automated notices, or external sends. Ambiguous or missing information must not be converted into an unfavorable characterization.

Changing that boundary requires a new assessment and legal review. Human review is an operational responsibility and does not cure an unlawful use, broken access control, or prohibited processing.

## Decision rights

| Role | Proposed responsibility | Authority boundary |
| --- | --- | --- |
| Executive risk owner / COO | Accountable for resourcing and stage-progression decisions | May authorize a defined scope after required findings; cannot waive applicable law or non-waivable requirements |
| Leasing director / business owner | Own intended use, reporting requirements, reviewer capacity, and business-value measurement | Cannot approve provider processing, technical security, or legal applicability alone |
| Governance program manager | Maintain inventory, coordinate reviews/dependencies, track evidence and prepare recommendations | Coordination does not confer specialist approval or tenant-selection authority |
| Fair-housing/legal reviewer | Determine applicable housing, screening, accessibility, notice, and contractual requirements | Provides qualified findings; no completed advice is assumed |
| Privacy lead | Assess data categories, purposes, rights, notices, retention, and relevant privacy requirements | Processing suitability requires evidence and confirmed applicability |
| Security lead | Assess authentication, case/record isolation, credentials, logs, and incident controls | Design and actual implementation must be evaluated separately |
| Engineering lead | Own architecture, data handling, boundary enforcement, and change implementation | Must not silently expand the assistant into eligibility or publication functions |
| Evaluation owner + independent reviewer | Define cases/metrics, execute evaluations, assess disagreements and limitations | Independence, staffing, and acceptance criteria require confirmation |
| Procurement lead | Obtain exact service terms, assurance evidence, incident/change commitments, and exit provisions | A vendor's presence in procurement does not approve this use case |
| Operations owner | Own runbook, monitoring, support, corrections, suspension, and retirement | Owner acceptance and operational coverage are required before live use |

All are proposed roles, not inferred commitments from actual employees. A real organization must document named identities, delegation, escalation, and separation of duties. Each deliverable has an accountable role; the governance manager tracks completion and evidence.

## Applicability and requirements register

This is a set of review questions, not a legal opinion. See the [source log](references.md) for sources accessed, secondary references, and access failures.

| Area | Question requiring qualified review | Proposed lead | Status / before-use requirement |
| --- | --- | --- | --- |
| Federal fair housing | What nondiscrimination, accommodation, accessibility, and related duties apply to the actual workflow and outputs? | Fair-housing/legal | Open; document applicable requirements and controls before real-data use |
| California housing and local rules | Which state protections, screening rules, and municipal requirements apply to the properties and process? | Fair-housing/legal | Open; exact municipalities and operative sources unconfirmed |
| Consumer reporting | Does any source, provider, or downstream use bring FCRA or California consumer-reporting rules into scope? What accuracy, dispute, notice, or related duties follow? | Legal + procurement | Open; exclude third-party credit, criminal, and eviction reports from the initial proposal pending separate review; exclusion does not itself establish an exemption |
| Privacy / automated-decision requirements | Is the entity covered, what processing is regulated, and which current requirements and effective dates apply? | Privacy/legal | Open; confirm exact entity, service, actual use, and relevant California rules; no blanket CCPA/ADMT conclusion |
| Data and contracts | Which fields may be collected, sent, retained, or disclosed under the applicable terms and duties? | Privacy/legal + data owners | Open; establish purpose, minimization, retention, notice/rights handling, and enforceable provider terms |

## Third-party policy — C-05

Assess the exact OCR/extraction, model, storage, and integration services, not just a provider brand. Obtain documented processing purposes, input/output reuse and training terms, retention exceptions, regions/subprocessors, isolation/security evidence, change/version notices, incident assistance, deletion/exit capability, and relevant contractual rights. Terms are unknown in this scenario; no provider is approved.

Procurement collects evidence; domain reviewers assess sufficiency. A questionnaire score cannot conceal a material processing or rights-related gap. Changes to provider, model, terms, or subprocessors trigger reassessment.

## Readiness gates

These are proposed company gates, not NIST-prescribed stages or thresholds.

| Gate | Required inputs | Accountable authority | Current position |
| --- | --- | --- | --- |
| G0: scope and governance | Defined use/prohibitions, roles, impact map, review/evidence plan | Business owner with governance coordination | Drafted blueprint; organizational acceptance absent |
| G1: synthetic sandbox | Approved tool choice; fictional dataset; no applicant systems or real records; named test/review owners | Executive delegate after relevant tool/security checks | Recommended conditionally; not approved or run |
| G2: real-data shadow evaluation | Applicability/processing clearances, exact input/permission design, evaluation results, reviewer readiness, response plan | Executive risk owner after required domain findings | Hold; evidence absent. No influence on actual housing decisions is authorized |
| G3: operational assistive use | Authorized shadow findings, residual-risk review, capacity, monitoring/recourse/change readiness | Executive risk owner with business and specialist recommendations | Hold; no pilot or evidence exists |

Stage submissions record what is supported, what is unknown, owners, conditions, and next review dates. Time pressure does not substitute for required evidence. Exceptions need scope, accountable owner, rationale, controls, authority, expiry, and review triggers; none has been granted. Non-waivable requirements cannot be overridden.

The readiness forum is coordinated by the governance program manager; the executive risk owner makes the stage decision. Inputs are the linked Map, Measure, Manage, source/applicability and domain-review records. Outputs are a dated disposition, conditions, owners, and next review point. Actual cadence and participants must be confirmed before an organizational review is claimed.
