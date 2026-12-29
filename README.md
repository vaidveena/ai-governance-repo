# AI Governance & Risk Management

**Governance Programs | AI Risk & Third-Party Assurance | Responsible AI Operations**

An evolving portfolio by [Veena Vaidyanathan](https://github.com/vaidveena), focused on translating governance expectations into ownership, risk decisions, practical controls, and ongoing oversight.

## Start here

Read the **[Internal AI Agent Governance Assessment](case-studies/internal-ai-agent/README.md)**: a worked portfolio simulation covering a project-status assistant, from business context and risk assessment through a deployment recommendation and monitoring plan.

For the step-by-step program-management work, explore the **[Intake-to-Decision Simulation](simulations/intake-to-decision/README.md)**: the original request, participant questions, scope decisions, and review evidence. Published as work in progress, with a short summary and resume point.

**Version 0.1 · 29 December 2026 · Design-stage assessment.** The scenario, organization, and role assignments are fictional. Controls are proposed; implementation and effectiveness are not established. This is a sample of an assessment approach, not a completed client engagement, certification, or legal opinion.

## Three connected pillars

| Pillar | Focus | Example artifact |
| --- | --- | --- |
| [AI Governance Program Management](pillars/governance-program-management.md) | Establish ownership, decision rights, workflows, and implementation priorities | [Operating model and approval gates](case-studies/internal-ai-agent/05-operating-model.md) |
| [AI Risk & Third-Party Assurance](pillars/risk-and-third-party-assurance.md) | Identify harms, assess vendor evidence, and track mitigation and residual risk | [Risk register](case-studies/internal-ai-agent/03-risk-register.md) and [vendor assessment](case-studies/internal-ai-agent/04-vendor-assessment.md) |
| [Responsible AI Implementation & Operations](pillars/responsible-ai-operations.md) | Translate expectations into oversight, evaluation, monitoring, and response | [Control and evaluation plan](case-studies/internal-ai-agent/06-controls-and-evaluation.md) |

## What the first assessment recommends

The proposed assistant reads approved project information and drafts a status update. A person reviews the output and publishes it separately. The assessment recommends **synthetic-data sandbox evaluation only**, with production use on hold until access, provider, evaluation, and oversight evidence is available. This is a portfolio recommendation; no organization has authorized a deployment.

Follow the reasoning: [scope](case-studies/internal-ai-agent/01-context-and-scope.md) → [impacts](case-studies/internal-ai-agent/02-impact-assessment.md) → [risks](case-studies/internal-ai-agent/03-risk-register.md) → [controls](case-studies/internal-ai-agent/06-controls-and-evaluation.md) → [decision](case-studies/internal-ai-agent/07-deployment-decision.md) → [monitoring](case-studies/internal-ai-agent/08-monitoring-and-response.md).

## Working simulation: from intake to decision

The [guided intake-to-decision simulation](simulations/intake-to-decision/README.md) follows a fictional team's initial request through clarification, evidence review, scope changes, and an accountable decision. It is being developed round by round, with participant choices and stakeholder responses retained as distinct records. Its overview records the current checkpoint and next participant task.

## Supporting technical work

Existing experiments remain in their own repositories. They illustrate selected mechanisms; they do not establish production control effectiveness.

| Project | Relevant demonstration | Boundary |
| --- | --- | --- |
| [Agent Replay](https://github.com/vaidveena/agent-replay) | Explicit approval, validation, allowed tools, and execution budgets | Deterministic simulation; no live agent or production authorization |
| [Trace Ledger](https://github.com/vaidveena/trace-ledger) | Inspection of recorded errors, retries, and timing | Synthetic examples; not an audit or continuous monitoring service |
| [Eval Set Studio](https://github.com/vaidveena/eval-set-studio) | Structured evaluation-data review and validation | Structural checks do not establish correctness, fairness, or representative coverage |

The case study's [source log](case-studies/internal-ai-agent/references.md) links to fixed project versions and records the limits of the evidence reviewed.

## Build and reuse

- [Roadmap](ROADMAP.md): how this portfolio will grow beyond the first assessment.
- [Risk register template](templates/risk-register.md) and [decision record template](templates/deployment-decision.md): reusable starting points derived from this case.
- [Learning log](learning-log/README.md): substantive changes, feedback, and open questions.
- [Upwork portfolio copy and sharing guide](sharing/upwork-portfolio.md): a description of this sample and a personal publishing checklist.
- [Contributing](CONTRIBUTING.md): how to give useful feedback.

Framework references support structured thinking. A mapping does not establish conformance. No numerical market forecasts, certification claims, or client outcomes are used in this portfolio.
