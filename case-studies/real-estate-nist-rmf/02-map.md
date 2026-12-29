# Map — Context, data, and applicant impacts

[Case overview](README.md) · NIST focus: MAP 1.1, 2.1, 5.1, 5.2.

**Status:** scenario assumptions and impact hypotheses. No applicant consultation, data inspection, provider integration, or empirical likelihood assessment has occurred.

## Intended task and users

The assistant organizes approved application records and drafts a source-cited account of document facts for authorized leasing reviewers. It flags unclear text or conflicting sources for inspection. It does not calculate eligibility, assign risk/quality labels, rank applicants, recommend decisions, infer protected traits, contact applicants, or generate adverse-action notices.

The actual housing decision remains in an independently governed human workflow. Reviewers must be trained and resourced to verify facts without treating an AI summary as evidence that overrides the underlying record. An applicant must have an accessible human route to provide information, raise an error, or seek appropriate assistance.

## Proposed data flow — C-02 and C-04

Applicant submission → trusted application/case boundary → approved field selection and minimization → reviewed OCR/extraction service where needed → reviewed model service → private source-cited draft → authorized human fact review → separately governed application process.

1. Bind every source and output to the correct application and authorized staff context.
2. Define document- and field-level access, not just staff login or property membership.
3. Approve inputs by purpose and necessity before any external processing. Use pseudonymous application IDs where useful; retain authoritative identity matching in the trusted system.
4. Exclude government identifiers, bank-account numbers, health/accommodation details, and other unnecessary sensitive material from proposed model inputs. Verify the actual filtering/redaction behavior; do not assume identifiers are absent because fields are labeled "redacted."
5. Third-party credit, criminal, and eviction reports remain outside this initial input proposal pending separate legal/provider review. Do not interpret their exclusion as resolving the system's legal status.
6. Limit logs to approved event metadata with restricted access and an approved retention/deletion schedule; raw documents and full prompts are not default diagnostic logs.

These are requirements, not implemented controls. The exact source collections, OCR errors, APIs, storage, provider settings, retention and identity design are not available. No real records are used in this portfolio.

## Affected people and impacts

| Actor | Potential benefit | Plausible harm / uncertainty | Required governance response |
| --- | --- | --- | --- |
| Applicants | Less repetitive document handling and clearer correction routes | Misstated facts, omissions, exposure of personal information, delay, or inaccessible review | Source verification, data minimization, equitable access, meaningful correction/escalation |
| Applicants using different languages or document formats | More consistent presentation if properly supported | Uneven extraction or summary quality; unsupported negative characterization | Representative evaluation slices, explicit limitations, qualified human fallback |
| People requesting accommodations or assistance | Appropriate human handling | Sensitive details inferred/disclosed or a support request treated adversely | Separate authorized human channel; review applicable obligations and disclosure controls |
| Leasing reviewers | Easier navigation of evidence | Automation bias, hidden context loss, workload pressure | Evidence access, training, authority to reject/correct, tested review capacity |
| Property manager and vendors | Potential administrative efficiency | Contractual/privacy failures, uncontrolled use, incident burden | Defined ownership, provider assurance, operational readiness and exit |

Benefits are hypotheses, not measured outcomes. Harms are plausible scenario paths, not findings that a named system discriminates.

## Assumptions and limits

- California is the selected market; precise properties, municipalities, entity coverage, and applicable rules are not established.
- A hosted generative service and OCR/extraction component are proposed; neither is selected or approved.
- Application records can contain direct identifiers, third-party details, ambiguous wording, and information unnecessary for the intended task.
- A fact summary can influence a human decision even if no explicit recommendation is generated. Oversight must address that effect.
- Removing protected attributes does not establish fairness; proxy information, documentation differences, omissions, and human use remain relevant.

The [risk register](04-manage.md) records provisional likelihood and severity assumptions. There is no incident dataset or comparable deployment evidence to quantify frequency. Before live use, incorporate relevant external evidence and stakeholder feedback, revisit likelihood/impact, and record unresolved uncertainty.

## Applicant feedback and recourse — C-06

Propose accessible web and human-assisted channels for correcting factual summaries, supplying clarifications, reporting inappropriate language/disclosures, and obtaining specialist handling. Do not let a feedback model decide the validity of an applicant's complaint. Record a human owner, acknowledgement/resolution targets, escalation, and permitted recordkeeping after legal/privacy review.

Before operational use, consult representative users and affected-community/accessibility expertise using appropriate recruitment and privacy safeguards. Capture what changed in response. No consultation has occurred in this simulation. Do not claim that a human alternative is equivalent until accessibility, workload, timing, and treatment have been evaluated.

## Proposed draft output — C-03

- Pseudonymous application ID and approved document inventory.
- Source-supported statements with document/page references and dates.
- Explicit missing, stale, illegible, or conflicting information.
- A visible draft label and human verification record.
- No eligibility score, recommendation, tenant-quality label, inferred protected trait, or automated communication.

Whether a fact belongs in the output depends on purpose and permission; accuracy alone does not authorize disclosure or use.
