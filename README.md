# AI Governance & Risk Management

**Governance Programs | AI Risk & Third-Party Assurance | Responsible AI Operations**

An evolving portfolio by [Veena Vaidyanathan](https://github.com/vaidveena), focused on translating governance expectations into ownership, risk decisions, practical controls, and ongoing oversight.

## Start here

Explore **[Governing AI-Assisted Rental Application Review](case-studies/real-estate-nist-rmf/README.md)**: a fictional California real-estate governance blueprint applying **NIST AI RMF 1.0** through Govern, Map, Measure, and Manage. It leads with **AI Governance Program Management**, supported by risk assessment, and ends in a documented readiness recommendation.

Read **[From AI Idea to Governed Review](case-studies/ai-use-case-intake/README.md)**: a completed worked intake example demonstrating **AI Governance Program Management** by turning an informal AI request into a scoped, accountable review—with clear ownership, evidence gaps, and a documented next step. Follow the request through clarification, scope decisions, proposed review routing, and a prepared assessment handoff.

For a broader assessment example, see the **[Internal AI Agent Governance Assessment](case-studies/internal-ai-agent/README.md)**, covering impacts, risks, proposed controls, deployment conditions, and monitoring.

For **Responsible AI Implementation & Operations**, explore **[Memory with Permission](case-studies/memory-consent/README.md)**: an implemented memory-consent controller with 27 executed synthetic scenarios, retained observations, and a browser demonstration.

**Evidence boundaries.** The portfolio includes fictional design scenarios and bounded technical demonstrations. Each example distinguishes proposed controls from actual implementation and test evidence. A completed portfolio example does not establish client delivery, certification, legal conclusions, or production readiness.

## Three connected pillars

| Pillar | Focus | Example artifact |
| --- | --- | --- |
| [AI Governance Program Management](pillars/governance-program-management.md) | Establish ownership, decision rights, workflows, and implementation priorities | [NIST AI RMF real-estate blueprint](case-studies/real-estate-nist-rmf/README.md) and [worked intake](case-studies/ai-use-case-intake/README.md) |
| [AI Risk & Third-Party Assurance](pillars/risk-and-third-party-assurance.md) | Identify harms, assess vendor evidence, and track mitigation and residual risk | [Risk register](case-studies/internal-ai-agent/03-risk-register.md) and [vendor assessment](case-studies/internal-ai-agent/04-vendor-assessment.md) |
| [Responsible AI Implementation & Operations](pillars/responsible-ai-operations.md) | Translate expectations into oversight, evaluation, monitoring, and response | [Implemented memory-consent controls and executed evaluation](case-studies/memory-consent/README.md) |

## Planned: ISO/IEC 42001-aligned operating model

**Primary pillar: AI Governance Program Management.** This proposed case is for leaders evaluating how an organization establishes, operates, reviews, and improves its AI management system (AIMS).

The case will use the **Plan–Do–Check–Act (PDCA)** cycle to demonstrate an operating model in action. The cycle repeats as AI applications, suppliers, and risks change.

| Phase | Purpose | Proposed case example |
| --- | --- | --- |
| **Plan** | Define scope, policy, objectives, roles, risk/impact assessment methods, and resources | Seabrook Residential identifies its AI applications, assigns owners, and establishes supplier-change requirements |
| **Do** | Apply assessments and controls, train staff, manage suppliers, operate approvals, and maintain records | Teams register tools, complete reviews, and follow the vendor-change workflow |
| **Check** | Monitor performance, evaluate objectives, conduct internal audits, and hold management reviews | An internal audit identifies a vendor-retention change that missed the required review |
| **Act** | Address nonconformities, investigate causes, implement corrective action, verify effectiveness, and improve the system | The organization resolves the responsibility gap, updates the workflow, and verifies subsequent changes receive review |

The management-system requirements span organizational context, leadership, planning, support, operation, performance evaluation, and improvement. Leadership, resources, communication, and documentation support the whole cycle.

The fictional organization will bring property-listing drafts, maintenance-request summaries, and rental-application evidence support under one management system. The story follows a missed supplier-change review through accountable action, verification, and management review.

**Portfolio story:** plan the governance system → operate it → discover a gap → correct the cause and verify improvement.

**Finish line:** one worked PDCA simulation with traceable records. This case is planned; no operating-model implementation, audit findings, corrective-action results, or certification are claimed. Detailed clause and Annex A mappings require verification against an authorized copy of the standard before publication.

## Internal-agent assessment recommendation

The proposed assistant reads approved project information and drafts a status update. A person reviews the output and publishes it separately. The assessment recommends **synthetic-data sandbox evaluation only**, with production use on hold until access, provider, evaluation, and oversight evidence is available. This is a portfolio recommendation; no organization has authorized a deployment.

Follow the reasoning: [scope](case-studies/internal-ai-agent/01-context-and-scope.md) → [impacts](case-studies/internal-ai-agent/02-impact-assessment.md) → [risks](case-studies/internal-ai-agent/03-risk-register.md) → [controls](case-studies/internal-ai-agent/06-controls-and-evaluation.md) → [decision](case-studies/internal-ai-agent/07-deployment-decision.md) → [monitoring](case-studies/internal-ai-agent/08-monitoring-and-response.md).

## Supporting walkthrough and optional extension

The [supporting walkthrough](simulations/intake-to-decision/README.md) retains the original intake, participant questions, fictional stakeholder responses, project roster, and decision records. Its optional engineering-review extension is paused. The completed intake example ends at the prepared assessment handoff.

## Supporting technical work

Existing experiments remain in their own repositories. They illustrate selected mechanisms; they do not establish production control effectiveness.

| Project | Relevant demonstration | Boundary |
| --- | --- | --- |
| [Memory Consent Lab](https://github.com/vaidveena/memory-consent-lab) | Explicit consent, purpose/owner checks, correction, forgetting, and pending-context invalidation | Deterministic controller; simulated identities; no model, durable database, or production authentication |
| [Agent Replay](https://github.com/vaidveena/agent-replay) | Explicit approval, validation, allowed tools, and execution budgets | Deterministic simulation; no live agent or production authorization |
| [Trace Ledger](https://github.com/vaidveena/trace-ledger) | Inspection of recorded errors, retries, and timing | Synthetic examples; not an audit or continuous monitoring service |
| [Eval Set Studio](https://github.com/vaidveena/eval-set-studio) | Structured evaluation-data review and validation | Structural checks do not establish correctness, fairness, or representative coverage |

The case study's [source log](case-studies/internal-ai-agent/references.md) links to fixed project versions and records the limits of the evidence reviewed.

## Build and reuse

- [Roadmap](ROADMAP.md): how this portfolio will grow beyond the first assessment.
- [AI use-case intake template](templates/ai-use-case-intake.md): capture a request, clarify scope, identify review routes, and document an intake disposition.
- [Risk register template](templates/risk-register.md) and [decision record template](templates/deployment-decision.md): reusable starting points derived from this case.
- [Learning log](learning-log/README.md): substantive changes, feedback, and open questions.
- [Upwork copy for the broader assessment](sharing/upwork-portfolio.md): its description and a personal publishing checklist.
- [Upwork copy for the intake example](sharing/upwork-intake-example.md): a description focused on governance program management.
- [Upwork copy for memory controls](sharing/upwork-memory-consent.md): a description focused on Responsible AI implementation and evaluation.
- [Upwork copy for the real-estate NIST case](sharing/upwork-real-estate-nist.md): a framework-led governance blueprint.
- [Contributing](CONTRIBUTING.md): how to give useful feedback.

Framework references support structured thinking. A mapping does not establish conformance. No numerical market forecasts, certification claims, or client outcomes are used in this portfolio.
