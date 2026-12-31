# Governed Vendor-Change Review with Hermes

*Testing a local agent’s evidence review and human-review handoff*

**Primary pillar: Responsible AI Implementation & Operations**

**Supporting pillar: AI Risk & Third-Party Assurance**

How can an AI agent help review a supplier change while keeping its evidence, authority, and unfinished work visible?

I developed a local vendor-change review experiment using Hermes Agent, Ollama, and Llama. The fictional supplier provides a maintenance-request summarization service and proposes retaining submitted content for 30 days. The workflow compares the notice with a baseline and company review requirements, then prepares a draft for human review.

**Status: early implementation experiment · Synthetic business inputs · Real local model runs · Structured agent handoff incomplete**

## The problem

A supplier’s data-handling change can require review even when its AI service produces the same summaries. A reviewer needs to identify changed terms, missing evidence, relevant specialists, and the next authorized decision.

The governance challenge is to give an agent useful investigative work while preventing a fluent answer or successful tool call from being mistaken for a completed review.

## What I built

- A fixed-step AI workflow and a Hermes adapter using local inference, with no paid API required.
- Three synthetic inputs: [approved baseline](https://github.com/vaidveena/hermes-vendor-review-lab/blob/main/cases/VCR-001/inputs/baseline.md), [supplier notice](https://github.com/vaidveena/hermes-vendor-review-lab/blob/main/cases/VCR-001/inputs/supplier-notice.md), and [company review requirements](https://github.com/vaidveena/hermes-vendor-review-lab/blob/main/cases/VCR-001/inputs/review-requirements.md).
- Two scoped agent tools: retrieve a named document and submit a draft. The application checks retrieval, packet structure, and exact citation passages.
- Fresh run profiles with persistent memory and background review disabled; retrieved evidence enters the current conversation context.
- Retained model outputs, failures, model metadata, and offline checks. No supplier-approval, messaging, or real-service action tool is exposed.

The [architecture](https://github.com/vaidveena/hermes-vendor-review-lab/blob/main/docs/architecture.md) explains the distinction between model, tools, context, memory, and stored evaluation records.

## Two scenarios in practice

*These are two observed situations within one synthetic case, not independent business-case evaluations.*

### 1. Valid structure accompanies a weak review

The larger fixed-step baseline produced valid fields and matching quotations, but proposed generic reviewers and weak recommendation evidence.

**Governance lesson:** format and quotation checks do not establish semantic support, completeness, or a sound decision recommendation. Human adjudication remains pending.

### 2. A useful narrative skips the required handoff

Hermes read all three documents and described the retention conflict. It recommended holding the changed arrangement for review, but did not call the required draft-submission tool.

**Observed outcome:** the application rejected the incomplete handoff. The narrative remains available for inspection; no draft was admitted through that agent path.

**Governance lesson:** explicit completion criteria and status matter alongside output quality and tool restrictions.

## Evaluation results

Seven actual development trials are retained across changing models, prompts, and adapters. They cover one synthetic case and do not establish a benchmark pass rate or a Hermes advantage over the fixed workflow.

Fifteen offline code checks passed during publication preparation. They are separate from model-quality evaluation and include the added concurrent-submission guard. That publication change has no new model trial claimed.

The implemented local retrieval path works. A validated structured agent handoff, independent human semantic assessment, and broader-case evaluation remain unfinished.

## Scope and limitations

The supplier, baseline approval, policy, and roles are fictional. The baseline’s no-retention term is newly authored for testing; no actual contract, legal finding, or vendor clearance is represented.

The runtime is application-restricted, with an additional Python network audit guard. It is not an OS sandbox guarantee. Disabled persistent memory does not imply deletion of local transcripts. Adversarial supplier instructions, operational users, representative multi-case performance, and production suitability have not been evaluated.

## Source code and evidence

- [Technical lab and run instructions](https://github.com/vaidveena/hermes-vendor-review-lab).
- [Recorded development trials and evidence limits](https://github.com/vaidveena/hermes-vendor-review-lab/tree/main/evidence).
- [Latest actual narrative and incomplete-handoff label](https://github.com/vaidveena/hermes-vendor-review-lab/blob/main/evidence/latest-draft.md).
- [Evaluation observations and next bounded work](https://github.com/vaidveena/hermes-vendor-review-lab/blob/main/evaluation/initial-observations.md).

*Developed with AI assistance. Actual code checks and model executions are distinguished from authored fixtures. This is an early portfolio experiment, not a client engagement, completed vendor assessment, certification, or deployment approval.*

[Return to portfolio](../../README.md)
