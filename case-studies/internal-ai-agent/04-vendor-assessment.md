# 04 — Third-party AI vendor assessment

[Assessment overview](README.md)

**Provider:** not selected. **Assessment outcome:** insufficient evidence to approve internal-data processing. **Scope:** proposed hosted model service and relevant retrieval/hosting dependencies.

This is a worked evidence-request and disposition example, not due diligence on a named provider. All answers are unknown. Marketing statements and generic trust-center badges alone would not close these questions.

| Area | Question | Evidence to request | Proposed reviewer | Current disposition |
| --- | --- | --- | --- | --- |
| Service scope | Which product, deployment option, model versions, and features are actually being purchased? | Service description, architecture, configuration and feature inventory | Engineering + procurement | Open; establish assessment boundary |
| Training and reuse | May inputs, outputs, or metadata be used for training, evaluation, or other purposes? | Product-specific contractual terms and relevant account settings | Privacy + procurement | Open; verify approved processing purposes |
| Retention and deletion | What is retained, for how long, including abuse-monitoring and backup exceptions? | Retention terms, exception details, deletion procedure and evidence | Privacy + security | Open; no internal-data approval |
| Location and subprocessors | Where is data processed and which subprocessors can access it? | Processing locations, subprocessor list, change notices, applicable agreements | Privacy/legal | Open; jurisdiction-specific review required |
| Security and isolation | How are customer data and credentials protected? | Relevant independent reports, scope, exceptions, access model, incident process | Security | Open; evaluate evidence scope and recency |
| Identity and connectors | Can the deployment preserve source permissions and revocations? | Integration design, identity flow, permission tests, connector scopes | Engineering + security | Open; local integration must also be tested |
| Service changes | How are model retirement, updates, and feature changes communicated? | Versioning policy, notice terms, available pinning and rollback options | Engineering + operations | Open; define reassessment triggers |
| Reliability and support | What failure behavior, limits, support, and escalation apply? | Service terms, status history, limits, support commitments, continuity plan | Operations | Open; test fallback and failure handling |
| Incident cooperation | What notice and investigation assistance are available after an incident? | Incident-notification terms and escalation contacts | Security + procurement | Open; align with response obligations |
| Exit | Can data, configuration, and operational records be removed or migrated? | Exit terms, export and deletion procedure, dependency inventory | Procurement + operations | Open; preserve a manual fallback |

## Decision rules

1. Do not send internal records to an unapproved service. Use only fictional, nonsensitive examples in any sandbox, subject to normal organizational tool approval.
2. Evaluate the exact service and configuration; consumer and enterprise terms may differ.
3. Record each response with a source, date, reviewer, evidence sufficiency judgment, and unresolved exception.
4. Route material processing, contractual, or security conflicts to the appropriate specialist. A combined questionnaire score must not hide a blocking gap.
5. Reassess before material provider, model, processing, connector, or subprocessor changes are accepted, and on the agreed periodic cadence.

## Vendor disposition in this simulation

**Internal-data use: hold.** R-04 and relevant R-01, R-06, and R-08 evidence gaps remain open. There is no vendor assurance conclusion and no completed legal or privacy determination.
