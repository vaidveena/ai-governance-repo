# 05 — Governance operating model

[Assessment overview](README.md)

All roles, authorities, and milestones are proposed for this fictional scenario. No real person is assigned an obligation.

## Decision rights

- **Business owner:** accountable for intended use, affected-user needs, reviewer capacity, and business value.
- **Engineering lead:** responsible for implementation, access boundaries, configuration, and rollback capability.
- **Evaluation lead:** responsible for test design and reporting; results should receive review by someone other than the implementer.
- **Security and privacy leads:** assess controls and processing in their domains and identify blocking gaps. Legal support resolves legal interpretation where required.
- **Procurement lead:** coordinates provider evidence and contracts; specialist reviewers determine sufficiency in their domains.
- **Operations lead:** owns the runbook, monitoring, incident coordination, and configuration inventory.
- **Governance decision owner:** accountable for documented release and residual-risk decisions within delegated authority. Cannot waive law or non-waivable organizational requirements.

If roles are combined in a small organization, explicitly record the arrangement and independent review mechanism.

## RACI

R = performs the work; A = accountable for the outcome; C = consulted; I = informed. Each row has one accountable role.

| Activity | Business | Engineering | Evaluation | Security/privacy | Procurement | Operations | Governance owner |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Define use and impacts | A/R | C | C | C | I | C | I |
| Collect vendor evidence | C | C | I | C | A/R | C | I |
| Implement controls | C | A/R | C | C | I | R | I |
| Evaluate release candidate | C | C | A/R | C | I | C | I |
| Decide pilot or production release | R | C | C | C | C | C | A |
| Monitor and manage incidents | C | R | C | C | I | A/R | I |
| Accept a time-bound residual risk | R | C | C | C | C | C | A |

Specialist sign-off requirements are recorded in the gate checklist in addition to this simplified RACI.

## Readiness gates

| Gate | Required evidence | Decision authority | Current status |
| --- | --- | --- | --- |
| G0: scoped use case | Intended use, data classification, affected people, owner, prohibited uses | Business owner | Draft artifacts prepared; not organizationally approved |
| G1: synthetic-data sandbox | Approved tool choice, fictional dataset, sandbox boundary, test plan, no internal connectors | Business owner, with engineering/security review | Recommended subject to evidence; not approved or executed |
| G2: internal-data pilot | Provider and privacy/security reviews; access tests; evaluation and oversight results; all risks treated or explicitly decided; incident and rollback readiness | Governance owner after required specialist reviews | Closed; implementation and evidence absent |
| G3: production | Time-bound pilot results, updated impact and residual-risk assessment, owner capacity, documented acceptance, monitoring and change readiness | Governance owner after business and specialist recommendations | Closed; pilot has not occurred |

An exception requires a named owner, rationale, compensating controls, expiry, and authorized decision. An expired exception blocks continued use. Synthetic-only scope is a constraint, not permission to bypass normal tool approval.

## Proposed implementation sequence

1. **Scope:** business owner validates intended use and impact assessment; identify jurisdiction and data requirements.
2. **Design:** engineering, security, privacy, and procurement define architecture and provider requirements.
3. **Sandbox:** evaluation lead and independent reviewer exercise synthetic scenarios and refine requirements.
4. **Pilot readiness:** close evidence gaps, record residual risks, and decide G2.
5. **Controlled pilot:** collect quality, oversight, incident, and workload evidence from an approved cohort.
6. **Release review:** decide G3, continue restricted evaluation, or stop.

This is dependency-based sequencing, not a promise of elapsed delivery time. Set actual dates only after owners and scope are confirmed.

## Framework organization

| NIST AI RMF function | Use in this assessment |
| --- | --- |
| Govern | Roles, policies, gates, review authority, exceptions, and evidence ownership |
| Map | Intended use, system boundary, context, affected people, impacts, and dependencies |
| Measure | Test protocol, evidence quality, reviewer checks, and monitored signals |
| Manage | Treatment choices, release conditions, incidents, suspension, and reassessment |

This is a function-level organizing map, not a comprehensive subcategory assessment or claim of NIST certification. ISO/IEC 42001 is a future management-system study reference; no clause mapping or conformance conclusion is made here.
