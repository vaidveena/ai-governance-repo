# Governing AI-assisted rental application review

## A worked NIST AI RMF implementation blueprint for California real estate

**Primary pillar:** AI Governance Program Management. **Supporting pillar:** AI Risk & Third-Party Assurance.

**Audience:** property-management leaders and prospective clients evaluating practical AI governance design.

**Status:** completed fictional implementation blueprint, using NIST AI RMF **1.0 (2023)**. Governance artifacts are drafted; technical controls, evaluations, legal reviews, and deployment approvals have not been completed. No real applicants, client engagement, NIST certification, or compliance conclusion is claimed.

## Project description

**Turn a proposed AI use case in housing into an accountable, evidence-based governance program.** A fictional California property manager wants AI to organize and summarize application evidence for human reviewers. This case applies Govern, Map, Measure, and Manage to define permitted use, decision rights, applicant impacts, evaluation requirements, vendor evidence, and readiness conditions.

The finish line is a complete **worked governance blueprint with a documented readiness recommendation**. It does not require deploying a screening product, evaluating real applicants, or completing an organization's specialist approvals.

## Business scenario and boundary

Seabrook Residential is a fictional property manager operating in California. Its leasing team wants help finding and accurately summarizing information in approved application records. Faster review and less transcription effort are hypotheses; no baseline or benefit has been measured.

The proposed assistant may organize approved documents, transcribe source-supported facts, cite their locations, and identify unclear or conflicting text for human inspection. It must not score or rank applicants, infer eligibility or protected characteristics, characterize tenant quality, recommend approval/rejection, or generate/send adverse-action decisions. Housing decisions remain in the separately governed human process.

Locations, entity characteristics, exact data, provider terms, and local rules must be established before legal applicability can be determined. Calling a system "support" does not itself resolve its legal classification or actual effect on applicants.

## Four functions, one connected example

| Function | Governance question | Worked deliverable |
| --- | --- | --- |
| **[Govern](01-govern.md)** | Who owns the risks, which uses are permitted, and who authorizes progression? | Charter, decision rights, legal-review register, vendor requirements, and readiness gates |
| **[Map](02-map.md)** | What does the system do, who can be harmed, and where does information flow? | System boundary, stakeholder impacts, data flow, constraints, and feedback needs |
| **[Measure](03-measure.md)** | What evidence would show whether the proposed safeguards work? | Evaluation protocol, metrics, proposed release criteria, reviewer exercises, and known measurement gaps |
| **[Manage](04-manage.md)** | How will risks be treated and readiness maintained? | Prioritized risk register, controls, monitoring, corrections, incident/change response, and retirement |

Govern is cross-cutting. Map, Measure, and Manage inform one another throughout the lifecycle; the documents are a reading order, not four one-time phases.

```mermaid
flowchart LR
    G[Govern: ownership, policy, authority] --> M[Map: context and impacts]
    G --> E[Measure: evidence and limitations]
    G --> A[Manage: treatment and decisions]
    M --> E
    E --> A
    A --> M
```

The [selected Core mapping](05-nist-core-mapping.md) links **18 verified AI RMF 1.0 outcomes** to the blueprint, proposed owners, and missing operational evidence. It is a tailored selection, not a complete applicability analysis or proof that the outcomes are achieved.

## Readiness recommendation

> **Proceed only to a synthetic-data sandbox after its conditions and ordinary tool approval are satisfied. Hold real-applicant processing and operational use pending the required evidence and authorized decision.**

The [decision record](06-readiness-decision.md) explains the options, conditions, and exact authority boundary. No actual sandbox or pilot has been approved.

## Trace one risk across the framework

A source document is unclear, and a generated summary presents an unsupported financial fact. **Govern** establishes factual-review responsibility and prohibits eligibility recommendations. **Map** records the potential harm to an applicant. **Measure** requires source-grounded evaluation and reviewer error-detection evidence. **Manage** keeps real-data use blocked until the issue is treated and defines correction and suspension paths if it later occurs.

This illustrates governance judgment without creating a tenant-selection algorithm or making a decision about any person.

## What this portfolio piece demonstrates

- Translating a voluntary framework into organizational responsibilities, evidence requests, and release conditions.
- Connecting applicant impacts to controls and measurable requirements.
- Coordinating business, engineering, fair-housing/legal, privacy, security, procurement, and operations roles.
- Making uncertainty and unresolved legal/technical evidence visible in a readiness recommendation.

Sources and access limits are recorded in the [source log](references.md). The [machine-readable source verification](source-verification.json) retains the selected official outcome descriptions and actual source-review metadata. Document/link checks are not AI-system tests: **no model, control, or applicant-outcome evaluation was executed for this blueprint**.

Prepared with AI assistance. The scenario and role assignments are authored; proposed owners have not accepted actual commitments. [Upwork copy](../../sharing/upwork-real-estate-nist.md) is available for personal review.

[Return to portfolio](../../README.md)
