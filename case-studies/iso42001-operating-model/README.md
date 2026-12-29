# An AI management system in action

## An ISO/IEC 42001-aligned operating-model simulation

**Primary pillar:** AI Governance Program Management. **Supporting pillar:** AI Risk & Third-Party Assurance.

**Audience:** leaders evaluating how to organize and sustain governance across multiple AI applications.

**Portfolio status:** completed worked PDCA simulation. All organizations, supplier notices, audit records, decisions, and verification outcomes are authored fictional exhibits. No organizational implementation, actual audit, technical test, client outcome, or certification is claimed.

**Alignment level:** illustrative management-system design. Detailed normative-clause and Annex A alignment has not been verified against an authorized copy of ISO/IEC 42001:2023; this is not a conformance or certification-readiness assessment. See [sources and limits](references.md).

## The story

**Establish an AI management system that maintains accountability as tools and suppliers change—and improves when a process fails.**

Seabrook Residential, a fictional California property manager, brings three AI use cases into one AI management system (AIMS): property-listing drafts, maintenance-request summaries, and rental-application evidence support. The last remains design-stage, consistent with the separate [NIST blueprint](../real-estate-nist-rmf/README.md).

A supplier announces a future retention change affecting the maintenance tool. The notice reaches a shared mailbox but is not recorded or assigned. A fictional internal audit discovers the missed review before the announced effective date. The organization suspends the affected integration, identifies the process cause, revises ownership and controls, verifies the revised workflow through authored tabletop cases, and reviews the outcome at management level.

The finding is closed **within the simulation**. The affected service remains on hold because correcting the governance process does not approve the supplier's new terms.

## One complete Plan–Do–Check–Act cycle

| Phase | Worked artifact | What it demonstrates |
| --- | --- | --- |
| **Plan** | [AIMS scope, objectives, inventory, and responsibilities](01-plan-operating-model.md) | Define organizational boundaries, accountable owners, risk/impact review, control selection and resources |
| **Do** | [Supplier-change workflow and missed notice](02-do-supplier-change.md) | Operate the process, retain evidence, and expose a handoff failure |
| **Check** | [Internal-audit finding](03-check-internal-audit.md) | Compare the simulated process with its own criteria and identify a supported nonconformity |
| **Act** | [Correction, root cause, action and effectiveness review](04-act-corrective-action.md) | Address the immediate issue and the systemic cause; evaluate the changed process |
| **Management review** | [Leadership review and decisions](05-management-review.md) | Consider objectives, findings, resources, unresolved risks, and improvement priorities |

Management review contributes to **Check** and directs subsequent **Act/Plan** work. Leadership, support, communication, and controlled records operate across the cycle; these are not isolated one-time project stages.

```mermaid
flowchart LR
    P[Plan: scope, objectives, owners] --> D[Do: operate supplier review]
    D --> C[Check: audit finds missed notice]
    C --> A[Act: correct cause and verify]
    A --> R[Management review: decisions and resources]
    R --> P
```

## Follow the evidence

**SUP-017** supplier notice → **CHG-017** retrospective change record and hold → **NC-01** internal-audit finding → **CA-01** corrective action → **V-01 to V-04** simulated verification → **MR-01** management review.

Each record identifies its source, responsible roles, decision boundary, status, and limitations. No actual person is represented as accepting a commitment or attending a meeting.

## Completion boundary

The deliverable is one self-contained operating-model case demonstrating a complete PDCA loop with traceable fictional records. An actual AIMS deployment, normative control-applicability assessment, operational effectiveness study, legal clearance, and certification are separate work.

[Upwork description](../../sharing/upwork-iso42001-operating-model.md) · [Sources and simulation rules](references.md) · [Portfolio repository](../../)
