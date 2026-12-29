# Round 1 — Fictional stakeholder responses

**Exhibit SIM-03 · Authored fictional responses · Exercise Day 1**

These responses were written by the facilitator in response to the participant's [four questions](03-clarification-request.md). They are simulated stakeholder assertions, not real correspondence, actual interviews, technical observations, or verified control findings. Additional scenario details introduced here extend the original request; they do not alter the preserved submission.

## Q-01 — Confidential projects and source access

**Maya, fictional PMO director:**

> The 40-project list includes seven projects with additional restrictions, mainly customer-confidential delivery work and security-remediation plans. Two of those are on our candidate pilot list. Those counts are from the PMO tracker; I have not had the data owners reconcile them with document permissions.
>
> We were thinking of 12 projects for the 12 PMs in the pilot. The connector would still cover all 40 because it already exists. I can ask the project owners for a list of what should be excluded, but we have not done that yet.

**Leo, fictional engineering lead:**

> The planned connector uses a service account with access to all 40 projects. The application would require corporate sign-in, but we have not designed the check that compares the requesting user's project permissions with the records being retrieved. The proposed interface lets a user select a project from a dropdown.
>
> We have not produced an access-control design or run cross-project access tests. Restricting the connector to an agreed project list is one possible change, but I need to assess effort and confirm how document permissions would be preserved.

**Evidence status:** claimed current design and proposed changes. No configuration, inventory reconciliation, authorization design, or test has been supplied. Hiding a project in a dropdown would not establish server-side enforcement.

## Q-02 — Report audience and distribution

**Maya:**

> Project audiences differ. Some reports can go to broad delivery channels; others belong only in restricted project channels. We have not created a report-recipient list for the pilot. The 12 PMs do not all have access to every candidate project's source material.
>
> I also want an executive digest that pulls out the biggest risks across the pilot projects. Its leadership channel has a broader audience than some restricted project channels. We have not checked whether every recipient may see every underlying detail. I had assumed the PM reviewing the draft would catch that.

**Leo:**

> The read-only description refers to the source connector. Publishing would be a separate channel integration. We have not specified destination authorization, recipient validation, or how a draft would be prevented from going to a broader channel.

**Evidence status:** distribution requirements and an additional aggregation request are now explicit as sponsor requests, not accepted scope. No audience/access matrix or publication control evidence is available. Source access, draft access, and destination access need separate examination.

## Q-03 — RACI, ownership, and hierarchies

**Maya:**

> Each project usually has a PM who prepares updates and a project sponsor who is accountable for its status. Business units already have project ownership lists, but they are not reconciled into one current map. The relevant data owner needs to confirm which audience is appropriate for restricted content.
>
> I own the business case for the assistant. We have not assigned an owner for a cross-project digest or for investigating incorrect reports. PMO and IT have not agreed who would operate the service. I would prefer to reuse existing ownership rather than create another management hierarchy.

**Leo:**

> Corporate sign-in gives us the user's identity. It does not automatically provide the project membership and content permissions we need. The organizational chart also will not answer every case, because people can work across business units. We need an explicit mapping and an enforcement design.

**Evidence status:** some business roles are described, but no reconciled RACI/access map or accepted operational ownership has been supplied. Maya's preference to reuse current structures is a fictional stakeholder preference, not a participant decision. The governance decision owner's authority remains as described in the scenario brief.

## Q-04 — Per-project reports versus aggregation

**Maya:**

> The first request is one report for each of the 12 pilot projects, on demand. I would also like the weekly executive digest in the pilot if the effort is small. We would expand to 40 projects later only if the pilot is useful.
>
> Scheduled Friday publication is a later idea. The publish button was intended for the first pilot, after the PM checks the draft. I am open to reviewing a smaller first scope, but I have not agreed to remove either the button or the digest.

**Leo:**

> We can assess per-project drafting separately from aggregation and channel publishing. I cannot yet commit to the access checks, evaluation work, or a revised delivery date without an agreed scope.

**Evidence status:** the sponsor has clarified requested capabilities and has expressed openness to negotiation. No narrowed pilot, implementation commitment, or revised schedule has been accepted.

## Information still missing

These answers clarify the request but do not complete the intake. Actual project/data classification and permissions, provider processing and contractual scope, output quality, oversight usability, operational ownership, logging, and response arrangements remain unestablished. There are no executed tests or specialist sign-offs.

## Participant's next task

Propose the first pilot-review boundary: what to include, what to defer, and what must be established before internal-data use. This is a scope recommendation for negotiation, not authorization to start. The next fictional stakeholder response will depend on the participant's proposal.
