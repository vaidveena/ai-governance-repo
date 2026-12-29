# Round 1 — Participant questions and clarification request

**Record SIM-02 · Participant input from the collaborative exercise, with facilitator editing · Exercise Day 0**

Veena supplied four questions. All four are retained. This record represents a role-play clarification request, not a message sent to real stakeholders. Professional wording below is a facilitator refinement, not an additional participant decision or approved organizational policy.

## Original participant questions

1. "Are there confidential projects in this list that requires further tightening of access controls, 1 account with 40 accessible projects is not a good security practice."
2. "Are these status reports accessible across the company or needs to be restricted to specific BUs and recipients based on projects?"
3. "How is RACI for each project determined. Do we need to define hierarchies"
4. "Is one status report to be generated for each of the 40 project or some level of aggregation needed?"

## Working clarification request

> Hi Maya,
>
> Before we choose the review path, I would like to clarify four areas that affect the proposed pilot's scope and controls:
>
> **Q-01 — Project confidentiality and source access.** Which of the 40 projects have restricted or confidential information, and which projects would the pilot actually use? With the proposed shared connector, how will the application ensure each user receives only records they are authorized to access? Please identify the existing data/access owners and any available permission design or evidence.
>
> **Q-02 — Report audience and distribution.** Who may see each generated report: its project team, a business unit, selected leaders, or the whole company? How will report destinations and recipients be checked against the sensitivity and permissions of the underlying information?
>
> **Q-03 — Ownership and authority.** Who prepares, checks, and owns the accuracy of each report? Who authorizes its audience and publication? Can we use existing project ownership, business-unit responsibilities, and access groups, and where are those mappings missing?
>
> **Q-04 — Reporting unit and aggregation.** Is the request for one update per project, a business-unit summary, or a cross-company rollup? Which levels are needed in the first pilot, and who would receive each output?
>
> These answers will help us define the pilot boundary and identify the appropriate review and evidence requests. They do not constitute approval to start the pilot.
>
> Veena — AI Governance Program Manager, simulation participant

## Why these questions affect the program

The following implications are facilitator interpretation of the participant's questions, not completed specialist findings.

| Question | Review implication |
| --- | --- |
| Q-01 | Establish source-data sensitivity, candidate projects, and whether access enforcement matches the user rather than merely the connector credential |
| Q-02 | Establish the output/distribution boundary; a derived report can disclose restricted information even if its source connector is read-only |
| Q-03 | Separate business accountability, technical permission rules, and publication authority; reuse existing structures where adequate |
| Q-04 | Distinguish project-level reporting from aggregation, which can introduce different audiences, interpretation needs, and disclosure risks |

## Coaching notes

**Shared credential:** a service account is not automatically an unsuitable design. Review least privilege, storage/rotation, audit attribution, server-side authorization, and permission changes. A broad credential combined with missing user-level enforcement presents a different situation from a bounded service identity with effective checks. This exercise has not tested either design.

**RACI and access:** RACI explains who does the work and who is accountable. Role-based or attribute-based access rules determine who may see data or take an action. An organizational reporting hierarchy is not sufficient evidence of permission to read every subordinate team's information. New hierarchies should be proposed only if existing ownership and permissions leave a documented gap.

**Scope:** a per-project report, a leadership digest, and automatic publication should be distinguishable capabilities in the intake, even if the sponsor initially describes them as one assistant.

Read the [authored fictional responses](04-stakeholder-responses.md), then develop the next review choice in the [workbook](02-review-workbook.md).
