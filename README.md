# AI Governance & Risk Management

**Governance Programs | AI Risk & Third-Party Assurance | Responsible AI Operations**

An evolving portfolio by [Veena Vaidyanathan](https://github.com/vaidveena), focused on translating governance expectations into ownership, risk decisions, practical controls, and ongoing oversight.

## Start here

Explore **[Governing AI-Assisted Rental Application Review](case-studies/real-estate-nist-rmf/README.md)**: a fictional California real-estate governance blueprint applying **NIST AI RMF 1.0** through Govern, Map, Measure, and Manage. It leads with **AI Governance Program Management**, supported by risk assessment, and ends in a documented readiness recommendation.

Read **[From AI Idea to Governed Review](case-studies/ai-use-case-intake/README.md)**: a completed worked intake example demonstrating **AI Governance Program Management** by turning an informal AI request into a scoped, accountable review—with clear ownership, evidence gaps, and a documented next step. Follow the request through clarification, scope decisions, proposed review routing, and a prepared assessment handoff.

For a broader assessment example, see the **[Internal AI Agent Governance Assessment](case-studies/internal-ai-agent/README.md)**, covering impacts, risks, proposed controls, deployment conditions, and monitoring.

For **Responsible AI Implementation & Operations**, explore **[Memory with Permission](case-studies/memory-consent/README.md)**: an implemented memory-consent controller with 27 executed synthetic scenarios, retained observations, and a browser demonstration.

For a local agent experiment, see **[Governed Vendor-Change Review with Hermes](case-studies/hermes-vendor-review/README.md)**: real local model runs against a synthetic supplier-change case, scoped retrieval and draft tools, and an explicitly incomplete review handoff. It leads with Responsible AI Implementation & Operations and supports AI Risk & Third-Party Assurance.

Try **[New Year Agent Checkup](case-studies/agent-checkup-2027/README.md)** for an inspecting-agent demonstration: eight authored configuration/evidence checks, a separate read-only Hermes inspector, and an actual local browser/model run. Its findings preserve missing evidence and remain separate from unreviewed model commentary.

**Evidence boundaries.** The portfolio includes fictional design scenarios and bounded technical demonstrations. Each example distinguishes proposed controls from actual implementation and test evidence. A completed portfolio example does not establish client delivery, certification, legal conclusions, or production readiness.

## Three connected pillars

| Pillar | Focus | Example artifact |
| --- | --- | --- |
| [AI Governance Program Management](pillars/governance-program-management.md) | Establish ownership, decision rights, workflows, and implementation priorities | [NIST AI RMF real-estate blueprint](case-studies/real-estate-nist-rmf/README.md) and [worked intake](case-studies/ai-use-case-intake/README.md) |
| [AI Risk & Third-Party Assurance](pillars/risk-and-third-party-assurance.md) | Identify harms, assess vendor evidence, and track mitigation and residual risk | [Risk register](case-studies/internal-ai-agent/03-risk-register.md) and [vendor assessment](case-studies/internal-ai-agent/04-vendor-assessment.md) |
| [Responsible AI Implementation & Operations](pillars/responsible-ai-operations.md) | Translate expectations into oversight, evaluation, monitoring, and response | [Memory-consent controls](case-studies/memory-consent/README.md) and [local Hermes review experiment](case-studies/hermes-vendor-review/README.md) |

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
| [Hermes Vendor Review Lab](https://github.com/vaidveena/hermes-vendor-review-lab) | Local model review, scoped tools, evidence validation, and incomplete-handoff detection | One synthetic case; seven development trials across changing versions; structured agent handoff and human semantic assessment unfinished |
| [Agent Checkup 2027](https://github.com/vaidveena/agent-checkup-2027) | Selected-project configuration checks, historical/current evidence separation, and a two-tool Hermes inspector | One retained local model/browser run; lab-specific criteria; commentary unreviewed; no control-effectiveness or deployment-approval conclusion |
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
