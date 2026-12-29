# Sources, version baseline, and evidence limits

[Case overview](README.md)

Source review: 29 December 2026. This blueprint deliberately uses **NIST AI RMF 1.0 (2023)**. Online framework pages can change or discuss revisions; this case does not claim adoption of a newer draft. Selected outcomes were verified against the AI RMF 1.0 Core/Playbook descriptions, retained in [source-verification.json](source-verification.json).

## Framework sources accessed

| ID | Source | What was inspected / use |
| --- | --- | --- |
| N-01 | [NIST AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) | Read the function descriptions and iterative/cross-cutting structure; confirms the functions are not a mandatory linear sequence |
| N-02 | [Official NIST Playbook JSON](https://airc.nist.gov/docs/playbook.json) | Retrieved structured outcomes; checked the 18 selected IDs/descriptions and retained them in the source-verification record |
| N-03 | [NIST AI RMF Playbook](https://airc.nist.gov/airmf-resources/playbook/) | Read its description of voluntary, context-tailored suggested actions; not a checklist requiring every suggestion |
| N-04 | [NIST framework landing page](https://www.nist.gov/itl/ai-risk-management-framework) | Version/context reference; the mapping itself is pinned to 1.0 rather than inferred from a mutable landing-page title |

The Core mapping paraphrases selected descriptions and identifies missing evidence. Selecting an outcome or drafting an artifact does not establish that it is achieved. No official endorsement, NIST certification, complete Core applicability review, or organizational maturity score is asserted.

## Context sources accessed

| ID | Source | Use and limits |
| --- | --- | --- |
| H-01 | [HUD: Housing Discrimination Under the Fair Housing Act](https://www.hud.gov/helping-americans/fair-housing-act-overview) | Read the overview of housing protections; contextual reference only. A webpage/enforcement summary is not a full legal applicability analysis |
| H-02 | [California Attorney General: Housing](https://oag.ca.gov/housing) | Read the housing/tenant-rights context and links to state resources. Does not resolve screening-specific, local, contractual or current-law obligations |
| P-01 | [California Privacy Protection Agency: Law & Regulations](https://cppa.ca.gov/regulations/) | Read the index distinguishing current, adopted, proposed, and future-effective materials. Actual entity coverage, ADMT relevance, operative text and effective dates remain for qualified review |
| S-01 | [42 U.S.C. § 3604, Cornell LII](https://www.law.cornell.edu/uscode/text/42/3604) | Read statutory text as a **secondary legal reference**, including rental nondiscrimination/accommodation context; no claim that this is a complete or authoritative current-law review |
| S-02 | [15 U.S.C. § 1681m, Cornell LII](https://www.law.cornell.edu/uscode/text/15/1681m) | Read statutory user-of-consumer-report context, including duties associated with certain actions; applicability and related provisions require counsel, even if the initial source list excludes third-party screening reports |

No comprehensive legal research or professional advice was completed. Statutes, rules, case law, local requirements, enforcement materials and effective dates must be checked against authoritative current sources for an actual deployment. The blueprint does not infer a lawful exemption from the narrow AI scope or human involvement.

## Material access limits

- The California Civil Rights Department housing page and the California legislative page for Government Code § 12955 returned HTTP 403 during this review. Their content was **not reviewed**. They remain relevant references for qualified follow-up: [CRD housing](https://calcivilrights.ca.gov/housing/) and [California legislative reference](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?sectionNum=12955.&lawCode=GOV).
- The attempted FTC landlord/consumer-report and statutory landing-page URLs returned HTTP 404; a CFPB tenant-screening URL returned HTTP 403. They were not used as reviewed authority.
- Attempted U.S. Code official section URLs returned HTTP 404. Cornell LII was used as a clearly identified secondary reference; authoritative validation remains pending.

Access failures do not imply a source or legal duty is absent. The applicability register remains open rather than treating incomplete access as legal clearance.

## What the case evidence is

- **Actual work:** drafted governance/impact/risk/evaluation/decision artifacts; inspected source text and structured NIST outcomes; checked links, IDs and internal traceability.
- **Authored scenario:** company, proposed system, role assignments, data assumptions, impacts, qualitative risk estimates, thresholds, and readiness gates.
- **Proposed:** all technical controls, evaluations, operational processes, specialist requests, and approvals.
- **Absent:** implementation, live provider/contract evidence, real applicant information, executed AI tests, consultation, specialist findings, risk acceptance, or deployment authorization.

Source and document checks support citation/structure accuracy only. They are not evidence that the proposed AI is valid, fair, private, secure, lawful, or effective.
