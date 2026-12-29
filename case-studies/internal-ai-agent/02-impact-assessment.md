# 02 — Responsible AI impact assessment

[Assessment overview](README.md)

## Affected people and plausible impacts

| Stakeholder | Potential benefit | Potential harm | Proposed response |
| --- | --- | --- | --- |
| Project managers | Faster preparation and better source navigation | Overreliance on an inaccurate draft; extra review burden | Source-level checks, uncertainty display, reviewer training, ability to reject |
| Employees described in records | Better visibility of blockers and support needs | Incorrect attribution, sensitive information exposure, unfair characterization | No performance scoring; minimize personal details; verify attributed claims; correction route |
| Project stakeholders | More consistent communication | Decisions based on fabricated commitments, dates, or status | Require traceable material claims and explicit conflicts; human publication |
| Document owners | Less repetitive information retrieval | Loss of control over restricted information | Enforce permissions before retrieval and limit downstream visibility |
| Security, privacy, and operations teams | Better insight into controlled use | Expanded incident burden and sensitive logging | Minimal logs, named response owners, defined suspension path |

These are scenario hypotheses. A real assessment would include user interviews and consultation with affected groups; none has occurred here.

## Responsible AI requirements

**Reliability:** distinguish reported facts from inferred summaries. Show source dates and conflicts. Abstain from unsupported material claims. R-02 and R-07 address these concerns.

**Privacy and confidentiality:** retrieve the minimum permitted data and avoid unnecessary personal details in drafts and logs. Do not assume access to source records authorizes every downstream use. R-01, R-04, and R-08 address these concerns.

**Transparency:** identify the output as an AI-assisted draft; provide source references, coverage limitations, and an indication of stale or missing information. A source reference alone does not establish that a claim is supported.

**Human oversight:** the reviewer needs access to the evidence, time to inspect it, and authority to reject or escalate. Human approval does not compensate for broken authorization or prohibited provider processing. R-05 addresses review effectiveness.

**Fairness in context:** uneven documentation could make some teams or employees appear less effective. Do not infer performance or blame from missing records. Evaluate attribution, loaded language, and variation in draft quality across project types and documentation styles. No fairness finding can be made without a justified evaluation population and evidence.

**Contestability:** provide an internal correction route for affected people, with human review of disputed claims and an escalation owner. Do not rely on another model to determine whether a complaint is valid.

## Unresolved questions before pilot

1. Which personal or sensitive fields can appear in inputs, drafts, and logs?
2. Who can access the private draft, and what happens when source permissions change?
3. Can a reviewer meaningfully verify claims within the expected workload?
4. How will source gaps and contradictory evidence be communicated?
5. Who investigates corrections and prevents recurrence?

## Assessment conclusion

The constrained use case may be worth evaluating, but benefits and safeguards remain unverified. Prohibit employment decisions and automatic publication, begin with synthetic data, and keep production approval dependent on the evidence gates in the operating model.
