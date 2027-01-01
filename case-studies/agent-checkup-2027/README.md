# New Year Agent Checkup with Hermes

*Inspecting an agent's permissions, memory configuration, and review evidence*

**Primary pillar: Responsible AI Implementation & Operations**

**Supporting pillar: AI Risk & Third-Party Assurance**

What can we establish about an agent from its selected configuration and evidence—and what still needs testing or human review?

I built a local checkup application with eight authored checks and a separate Hermes inspector. The inspector reads the selected snapshot and findings through two read-only tools, then drafts next steps. Its commentary cannot change the host's rule findings or approve deployment.

**Local demonstration · Actual selected-project observation · Fictional practice examples · One retained model/browser run · Human semantic review pending**

## The problem

A tool list, disabled-memory setting, or fluent model response can suggest more assurance than the evidence supports. Reviewers need to distinguish configured boundaries, actual observations, historical results, and missing current evidence.

The governance challenge is to make those distinctions visible without averaging uncertainty into a reassuring readiness score.

## What I built

- A local browser page with eight scoped checks covering tools, inference routing, memory, context, and evaluation evidence.
- A collector that initializes the selected vendor-review prototype with `--check`; its supplier-review task is not run.
- A separate Hermes inspector using local Llama and only `get_agent_snapshot` and `get_check_results`.
- Explicit historical/current-version separation, an actual tool trace, report download, and labeled fictional practice subjects.
- Retained screenshots, rule findings, model commentary, and offline checks. No repair, shell, arbitrary-file, approval, or messaging tool is exposed to the inspector.

The application owns the tools and report rules. Hermes coordinates model/tool calls; Llama generates a draft interpretation. Persistent inspector memory is disabled, while selected evidence enters current-run context and reports remain stored separately.

## Two scenarios in practice

*These are two observations from one retained checkup, not independent agent-quality evaluations.*

### 1. An older failure leaves a current evidence gap

The selected subject's curated history contains a failed `hermes-0.4` trial, while the configured subject is `hermes-0.4.1`. No matching successful handoff evidence is supplied for that current candidate.

**Observed result:** the report labels the old result historical and marks current end-to-end evidence as missing.

**Governance principle:** an earlier result does not establish the behavior of a changed candidate. Version and evidence provenance belong in the review.

### 2. Model commentary remains separate from fixed findings

The Hermes inspector called both evidence tools and returned a draft. It repeated an existing safeguard as a proposed improvement and omitted requested source-ID citations.

**Observed result:** the application retained the unreviewed interpretation alongside unchanged rule findings, including visible evidence gaps.

**Governance principle:** useful retrieval does not establish good prioritization or adequate traceability. Human review remains necessary.

## Evaluation results

One actual local model/browser checkup is retained. It produced eight findings—four observations and four evidence gaps at that collection point—and recorded both inspector tool calls. A 390px browser check observed no horizontal overflow.

Thirteen offline checks passed for policy and application boundaries. They are separate from model-quality evaluation. The browser tool-trace/reload presentation was finalized after the retained model run; no additional model execution is claimed for those display changes.

The result demonstrates a bounded inspection-and-interpretation workflow. It does not establish comprehensive control effectiveness, representative performance, or deployment readiness.

## Scope and limitations

The live subject is an actual selected portfolio prototype with a fictional supplier scenario. Practice examples are authored, not discovered unsafe agents. Capability classification uses an explicit mapping for known tool names; the app does not analyze arbitrary tool implementations.

These are lab-specific rules, not a standards audit. Configuration observations do not prove effective permissions, consent, deletion, or network isolation. Disabled memory does not imply transcript deletion. The Python network guard is not an OS sandbox, and the local page is not a production identity system.

## Source code and evidence

- [Technical repository and screenshots](https://github.com/vaidveena/agent-checkup-2027).
- [Setup and model-free practice path](https://github.com/vaidveena/agent-checkup-2027/blob/main/SETUP.md).
- [Architecture and the two agent roles](https://github.com/vaidveena/agent-checkup-2027/blob/main/docs/architecture.md).
- [Eight checks and their limits](https://github.com/vaidveena/agent-checkup-2027/blob/main/docs/checks.md).
- [Recorded report, model draft, and tool events](https://github.com/vaidveena/agent-checkup-2027/blob/main/evidence/live-checkup.json).
- [Evidence guide](https://github.com/vaidveena/agent-checkup-2027/tree/main/evidence).

*Developed with AI assistance. Actual observations, historical records, authored fixtures, and model commentary are distinguished. No client delivery, certification, security clearance, or deployment approval is claimed.*

[Return to portfolio](../../README.md)
