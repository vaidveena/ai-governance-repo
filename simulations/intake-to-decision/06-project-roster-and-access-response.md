# Round 2 — Fictional project roster and access response

**Exhibit SIM-05 · Facilitator-authored fictional responses and project inventory · Exercise Day 2**

All project names, IDs, roles, classifications, and statements below are invented for the exercise. This is not an export from a real system, actual access approval, or a verified data inventory. It responds to the [participant's scope request](05-iteration-1-scope-proposal.md).

## Maya — Business scope response

> Agreed on preparing one report per project for iteration 1. I nominate the 12 projects below from the PMO list. We can defer the executive digest while we establish individual reports. The other 28 projects are outside this proposed iteration.
>
> Two of the 12 have additional restrictions. I have marked them rather than assuming that a pilot exemption exists. The appropriate owners still need to confirm classifications, specific source records, reviewers, and permitted audiences. The PM identifiers below are placeholders until we reconcile them to named users and existing permissions.
>
> I would still like the publish button, but I understand we need an explicit decision on whether it belongs in iteration 1. I am not authorizing access or the start of the pilot with this list.

**Scope status:** individual reports and a 12-project target are aligned between the participant's proposal and this fictional sponsor response. The sponsor agrees to defer the digest. The exact project membership is nominated, not finally baselined: the participant has not yet decided how to handle the two restricted candidates, and data/access approvals are absent. Publication remains open.

## Nominated 12-project list

| ID | Project | Business unit | Proposed preparer | Sponsor-reported classification | Proposed output audience |
| --- | --- | --- | --- | --- | --- |
| HLP-001 | Customer onboarding workflow | Customer Delivery | PM-01 | Internal — provisional | Authorized project team; membership to confirm |
| HLP-002 | Delivery milestone dashboard | Customer Delivery | PM-02 | Internal — provisional | Authorized project team; membership to confirm |
| HLP-003 | Implementation playbook update | Customer Delivery | PM-03 | Internal — provisional | Authorized project team; membership to confirm |
| HLP-004 | Customer integration planning | Customer Delivery | PM-04 | Internal — provisional | Authorized project team; membership to confirm |
| HLP-005 | Enterprise customer rollout | Customer Delivery | PM-05 | Restricted — customer-confidential; provisional | Restricted project group only; owner approval pending |
| HLP-006 | Platform release coordination | Product Platform | PM-06 | Internal — provisional | Authorized project team; membership to confirm |
| HLP-007 | Developer portal refresh | Product Platform | PM-07 | Internal — provisional | Authorized project team; membership to confirm |
| HLP-008 | Observability rollout | Product Platform | PM-08 | Internal — provisional | Authorized project team; membership to confirm |
| HLP-009 | Security-remediation program | Product Platform | PM-09 | Restricted — security-sensitive; provisional | Restricted project group only; owner approval pending |
| HLP-010 | Procurement workflow refresh | Business Operations | PM-10 | Internal — provisional | Authorized project team; membership to confirm |
| HLP-011 | Internal reporting cleanup | Business Operations | PM-11 | Internal — provisional | Authorized project team; membership to confirm |
| HLP-012 | Knowledge-base migration | Business Operations | PM-12 | Internal — provisional | Authorized project team; membership to confirm |

The two restricted entries are consistent with SIM-03's sponsor assertion that two of the 12 pilot candidates have additional restrictions. The remaining five restricted projects in the 40-project population are not identified or included here. "Internal" does not mean public, free of personal data, or approved for AI processing.

Each row still needs a named business sponsor, relevant data owner, actual preparer/reviewer identities, approved record collections, audience group, and classification/access confirmation. A project label does not define permissions for every document or comment within it.

## Leo — Engineering response

> I can work from a final project list to propose a narrower connector configuration. The existing broad credential is not evidence that the application is ready for this pilot. We still need the requesting-user permission check, handling of restricted documents within projects, draft isolation, and revocation behavior.
>
> I can prepare a design for review, but I have not provisioned a new connector, confirmed a delivery date, or executed access tests. The provider processing path still needs to be identified before real project content is sent to the model.

## Priya — Security response

> Separate Veena's governance-review access from the users' reporting access and the application's service identity. Start the review with a sanitized inventory and existing role/permission mappings. Request only the content necessary for a defined task, with owner approval.
>
> Reducing the connector from 40 projects to 12 helps define its scope, but the application must still enforce each user's permissions and any finer restrictions within those projects. Demonstrate denials across users and projects, correct handling of revoked access, and prevention of draft leakage before requesting internal-data pilot approval.

This is an authored fictional security recommendation, not a completed security review or actual authorization. No access-design evidence has been evaluated.

## Proposed access request matrix

**All rows describe requirements for review; no access has been granted.** Approver roles are proposed and must be reconciled with the organization's actual authority and policies in a live engagement.

| Recipient / purpose | Minimum proposed access | Approval or review route | Evidence or condition before provision/use |
| --- | --- | --- | --- |
| Governance coordinator / scope and evidence review | Read-only project inventory, classifications, owner/audience mappings, permission design, and review records; sanitized content samples if necessary | PMO/business owner for inventory; relevant record/data owners for restricted review material | Defined review purpose and named identity; no default access to all source content, credentials, or employee records |
| Each report preparer / prepare their project report | Existing authorized access to the approved records for their assigned project; private draft access | Project/data owners through established IT access process | Named-user mapping; no automatic access to the other 11 projects; record-level restrictions preserved |
| Report reviewer / verify a specific draft | Access to that draft and sufficient authorized source evidence to check it | Business/project owner and relevant data owners | Named reviewer, authority to reject/correct, and permission to inspect the evidence; no blanket BU-wide entitlement |
| Assistant service identity / retrieve scoped records | Only required read scopes for the agreed project/record allowlist; no source writes or channel-posting permission in this access request | Engineering requests; data owners and security review; IT provisions under policy | Approved design, user-level and finer-grained authorization, approved provider/data flow, credential controls, and test evidence; no broad-access fallback |
| Operations/security / support and investigate | Restricted operational metadata and configuration needed for the role | Service owner and security under policy | Named ownership, event schema, retention, and time-limited exceptional content access process if necessary |

For the assistant identity, draft-only retrieval access is the facilitator's proposed minimum to review. The participant has not yet decided the publish-button scope. If publication is later included, define and assess a separate action and destination-permission request rather than silently broadening this one.

Access provision and permission to send data to a model are separate decisions. Confirm the exact service, processing terms, configuration, and relevant specialist reviews before internal records are processed. Sanitized samples must also be checked for residual sensitive information.

## What is available now in the exercise

- The sponsor's nominated roster and the role-based access requirements above.
- The [working report template](07-working-project-report.md), which contains no real project status or source content.
- Earlier intake and response records.

Not available: actual project documents, real logins or credentials, validated permission configuration, approved provider terms, test results, or pilot approval. No tool or connector has been accessed or provisioned.

## Participant's next choice at receipt

Decide whether to retain HLP-005 and HLP-009 as candidates subject to their additional review, or ask Maya to nominate two alternatives so iteration 1 still targets 12 projects. Replacing them could simplify the first scope, but would not waive ordinary access, provider, data, and evaluation requirements. No substitutes have been invented or accepted in this exhibit.

**Subsequent participant choice:** [SIM-06](08-restricted-project-retention.md) records retention of both projects for assessment. The statements above preserve the position when this exhibit was prepared.
