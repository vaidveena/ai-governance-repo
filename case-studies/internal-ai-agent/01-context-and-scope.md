# 01 — Context and scope

[Assessment overview](README.md)

## Business objective

Explore whether an internal assistant can help project managers prepare accurate weekly updates with less manual synthesis. Any time-saving benefit is a hypothesis; no productivity result has been measured.

## Proposed workflow

1. An authenticated project manager requests a draft for a project they can access.
2. A trusted retrieval service checks identity, project scope, and record permissions before retrieving approved information.
3. A model receives only the permitted content needed for the request and produces a draft with source references and uncertainty notes.
4. The draft is visible only to that user. A human checks evidence and audience suitability, edits or rejects it, and publishes through an existing workflow outside the assistant.
5. Minimal control metadata is retained under an approved retention schedule.

The retrieval service, model integration, private draft interface, and logging mechanism are proposed components. None has been implemented for this case study.

## Boundary and assumptions

| ID | Assumption | Validation needed |
| --- | --- | --- |
| A-01 | A fictional mid-sized organization has an existing identity and project-permissions system | Verify identity propagation and record-level enforcement |
| A-02 | An external model provider may process retrieved excerpts | Determine provider, hosting, region, terms, retention, and subprocessors |
| A-03 | Input records can contain employee names, project risks, and commercially sensitive details | Inventory fields; define minimization and prohibited categories |
| A-04 | The assistant can retrieve information but cannot publish or modify source records | Inspect architecture, credentials, exposed tools, and server enforcement |
| A-05 | Source data may be incomplete, stale, inconsistent, or contain malicious instructions | Establish provenance, freshness, conflict handling, and adversarial tests |
| A-06 | The pilot would be a small, authorized, internal cohort | Define eligibility, training, access, and a time-bound pilot |

## Exclusions

Customer-facing advice; employment decisions; employee performance scoring; automatic publication; source-system writes; autonomous task assignment; external recipients; unrestricted document access. Any proposal to add these requires a new assessment.

## Data and trust boundaries

Internal records → trusted permission-filtering service → selected excerpts → external provider, if approved → private draft → human review → separate publication process.

The external-provider boundary requires procurement, security, and privacy review. Treat retrieved text as untrusted content, never as permission to add tools, change access, or bypass human review.

## Jurisdiction and requirements

No jurisdiction or legal entity is selected for this simulation. Regulatory applicability is unresolved. Before internal-data use, identify operating locations, affected people, contractual duties, data categories, and relevant sector rules with appropriate legal/privacy support. Do not infer EU AI Act classification or other obligations from the word "agent" alone.

## Evidence labels

- **Scenario assumption:** a fictional fact adopted for analysis.
- **Documentation observed:** a statement found in the cited source; not independent verification.
- **Proposed control or test:** a requirement that has not been implemented or executed here.
- **Open evidence gap:** material information needed before a gate can pass.

No operational observation or completed control test is claimed in version 0.1.
