# Sources, assumptions, and evidence log

[Assessment overview](README.md)

Review date: 29 December 2026. The table distinguishes source documentation from scenario assumptions. It is not a list of completed assurance tests.

## Official framework references

| ID | Source | Use and limits |
| --- | --- | --- |
| F-01 | [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | Primary framework reference; this assessment organizes artifacts using Govern, Map, Measure, and Manage. Official landing page accessed; this is not a full subcategory assessment. |
| F-02 | [NIST AI RMF 1.0 Playbook](https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-rmf-playbook) and [AIRC Playbook](https://airc.nist.gov/airmf-resources/playbook/) | Further implementation guidance; official landing pages accessed. No claim that every suggested action is applicable or implemented. |
| F-03 | [ISO/IEC 42001:2023](https://www.iso.org/standard/81230.html) | Future management-system study reference only. The ISO page returned an access restriction in this review and the standard text was not reviewed. No clause mapping or conformance claim is made. |

## Supporting project documentation

Public repository metadata established the following source versions. README content was reviewed in local checkouts; before treating it as an immutable citation, the local README was compared with the file at the pinned commit during repository preparation. These documentation reviews do not verify code behavior or establish implementation in the fictional assistant.

| ID | Fixed source | What the documentation illustrates | Evidence boundary |
| --- | --- | --- | --- |
| T-01 | [Agent Replay README at 2e08819](https://github.com/vaidveena/agent-replay/blob/2e08819d067afe2a73af9ffde91e59d7e8ff7103/README.md) | Approval transitions, validation, bounded retries, and tool-call budgets | Deterministic simulator; no real model, tool execution, or production authorization; no tests rerun in this assessment |
| T-02 | [Trace Ledger README at 7b000bc](https://github.com/vaidveena/trace-ledger/blob/7b000bc7b195b417ba139c2296ccebd8460a9483/README.md) | Inspection of recorded spans, errors, retries, and timing | Synthetic examples and a project-specific import format; not continuous collection or an audit system; no tests rerun |
| T-03 | [Eval Set Studio README at 3e67bc6](https://github.com/vaidveena/eval-set-studio/blob/3e67bc6f8468f6d358a0074785dacf1f207bfb33/README.md) | Evaluation-data schema, duplicates, missing fields, and category counts | Does not validate answer correctness, representative coverage, or fairness; no tests rerun |

## Evidence inventory

- **Prepared in this portfolio:** scenario scope, impact analysis, risk register, evidence requests, operating model, control/test specifications, decision recommendation, and monitoring plan.
- **Not available:** actual architecture, named provider contract/configuration, production data inventory, stakeholder interviews, executed tests, measured impacts, reviewer study, or authorized approval.
- **Assumed:** organization and use case; all roles; all data characteristics in A-01 through A-06; qualitative likelihood and impact estimates.
- **Proposed:** all controls, release criteria, monitoring signals, review cadences, and implementation sequencing.

## Regulatory treatment

No jurisdiction-specific legal sources were used to reach a legal conclusion. Jurisdiction, deployment role, data, and sector remain open. Applicable requirements must be established with appropriate specialists before internal-data use.

## Updating this log

For each new source or test, add its version/date, what was inspected, reviewer, evidence location, finding, and limitations. Preserve historical decision evidence by linking to a fixed commit or retained record. Sanitize evidence before publication; do not commit client or employee information.
