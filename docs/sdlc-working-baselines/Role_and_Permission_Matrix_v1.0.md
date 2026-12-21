# AIPC_Role_and_Permission_Matrix_v1.0.docx

> **Reference copy — extracted text, not a replacement for the original formatted document.** Source: [Google Drive working baseline](https://drive.google.com/file/d/1y_p6u-i2FiXYdkKiDv8cC6lCkNFj5W4u/view). Retrieved 21 December 2026. Tables, diagrams, formatting, pagination and embedded content may be altered or omitted by text extraction. The Drive document remains the authoritative editable baseline. This copy does not confer approval, production authorization or a change to current requirements.

---

PRODUCT DEFINITION / SOLUTION DESIGN
Role & Permission Matrix
Role catalog, resource-level authorization, segregation of duties and test cases
Version 1.0  |  10 December 2026  |  Draft working baseline for project-team review
All India Professionals’ Congress (AIPC). Inherits the BRD, PRD, Information Architecture (IA), User Journeys (UJ), Application Architecture (ARC) v1.0 and DGR v0.3. Design recommendations are not institutional approval or production authorization.
1  Authorization policy
Use RBAC for coarse duties plus resource/attribute checks for ownership, purpose, geographic and domain scope, assignment, status and effective time. Deny by default; explicit denial overrides a grant. A free account, verified professional, paid fellow, expert and office bearer are independent statuses. No privilege from payment or patron recognition. Public service remains independent of political support.
Policy ID
Rule
AUTH-01
Server verifies identity, active grant, resource, action, purpose, scope and policy version on every request, including exports, jobs and search. UI hiding is not security.
AUTH-02
Use an explicit active role context; no automatic union across conflicting roles. Require object relationship in addition to geographic/domain scope.
AUTH-03
Privileged MFA, effective-dated grants, approval record and periodic recertification. Revoke sessions and cached privileges on loss of authorization.
AUTH-04
Separate maker/checker; prohibit own approval of financial changes, expert authorization, response review, publication and privileged grants.
AUTH-05
Emergency access requires documented purpose, narrow scope, time limit, independent approval where feasible, audit and post-review. No blanket administrator read.
Notation: R = read; W = create/update; S = submit; A = approve; X = execute authorized action; — = deny. All permissions shown are proposed minimums, subject to institutional appointment and service gates.
2  Identity and role catalog
Roles are composable only through explicitly approved assignments. Role IDs below are new design identifiers.
Role
Scope / lifecycle
Default access
R01 Visitor
Unauthenticated
Public reviewed content; public-safe intake.
R02 Account holder
Own account; verified contact for private tracking
Own profile, cases, privacy requests.
R03 Applicant
Own verification application
Submit evidence, appeal, approved payment intent.
R04 Fellow
Own active term
Own benefits, receipt and usage; public access unaffected on expiry.
R05 Expert
Active approved scope and assignment
Assigned redacted question; draft response; own availability.
R06 Volunteer / champion
Opt-in activity; approved recognition
Own tasks, history; no extra private-data rights.
R07 Chapter officer
Approved org unit / duty
Chapter activities and aggregate reports.
R08 Domain coordinator
Approved domain and jurisdiction queue
Triage, cluster review, assign, scoped workload.
R09 Verifier
Assigned verification check
Minimum evidence, attribute decision; no unrelated profiles.
R10 Professional reviewer
Assigned response/authorization review
Review sources, accuracy and scope; independent approval.
R11 Content editor / publisher
Content scope; author vs approver grant
Draft, review, publish or retire as assigned.
R12 Finance maker
Authorized ledger/account scope
Match settlement, propose adjustment.
R13 Finance checker
Separate finance approval grant
Approve/reject adjustment, no self-approval.
R14 Institutional admin
Explicit configuration / grant scope
Role and coverage changes; no general private-data read.
R15 Security/privacy officer
Assigned incident or privacy request
Restricted audit and authorized investigation.
Expert review panel, appointment approver and publisher are sub-grants, not implied by a job title. Non-fellow expert and expired-fellow rules remain DGR-019/022 gates.
3  Public and private resource permissions
Each cell lists only affirmative rights; all unlisted rights are denied. Own and assigned mean enforced object-level relationships.
Resource / action
Allowed role and condition
Explicit denial / guard
Reviewed public content: R
R01–R15; published, current, authorized audience
Unpublished/retired private versions not searchable.
Account/profile: R/W
R02–R04 own; operations only permitted attributes for assigned purpose
No bulk member export by chapter, donor or expert.
Verification: S/R/W/A
R03 own S/R status; R09 assigned R/W decision; independent appeal reviewer A as authorized
Evidence temporary; no ordinary admin, finance or expert access.
Fellowship/entitlement: R/S/X
R03 eligible S; R04 own R; system X after settlement; R12/13 transaction only
Cannot pay before eligibility; no office/expert grant from settlement.
Case original: S/R/W
R01 public-safe S; R02–04 own R/W clarification; R08 assigned minimum context
Other requesters, chapter and finance denied; anonymous reference cannot expose private case.
Cluster & assignment: R/W/X
R08 scoped R/W/X; R05 assigned redacted R; R10 assigned R
No raw cross-case browsing, public availability or automated assignment approval.
Expert registry: R/W/A
R05 own availability W; R08 scoped R; R10 panel sub-grant A; approved authorized ops only
No public hours, rankings or contact roster.
Answer: W/S/A
R05 assigned W/S; R10 independent A; system X delivery to eligible own cases
No author self-approval; no unreviewed personalized response.
Knowledge version: W/A/X
R11 author W/S; publisher sub-grant A/X after professional and privacy review
Private answer approval does not imply publication.
Traceability: FR-02/03/04/06–08/11–13/15/18–25/30; UJ-01–09; OPS-01–06; ARC M01–M06/M10.
4  Institutional and platform permissions
Activity, financial and administrative data remain purpose-separated.
Resource / action
Allowed role and condition
Explicit denial / guard
Participation / recognition
R06 own R/W/S; R07 scoped activity; assigned recognition reviewer A
Consent required for public recognition; no inference from service or credentials.
Events / community
R01 public R; R02/04 allowed participation; R11 or moderator sub-grant W/A
Later FR-09/10/27 gated; private titles excluded from index.
Org units / assignments
R07 scoped activity R/S; R14 appointed config W/S; independent authorized approver A
No self-grant or automatic access to confidential cases.
Coverage activation
R14 proposes; authorized second approver A/X after readiness
Scope activation does not expand record access.
Transactions / receipts
R04 own R; R12 scoped R/W/S; R13 independent A; service X settlement
No raw payment credentials; finance cannot read private case text.
Reserve / reporting
R12 prepares; R13 authorized review; treasury-approved report only
No investment action; no individual donor access by chapter.
Aggregate metrics
R07/08 scoped; R14 authorized aggregate; R15 as needed
Suppress small groups; no political targeting, raw case exports or inferred affiliation.
Policy / role grants
R14 authorized W/S; independent approver A/X; R15 audit R
No blanket superuser; no self-grants or out-of-scope appointment.
Privacy / grievance
R02 own S/R; R15 assigned R/W; independent appeal sub-grant
No unrestricted data browsing; deletion and legal exceptions logged.
Audit / incident
R15 scoped R; approved break-glass; system append only
No ordinary edit/delete, OTP, evidence images or raw case payloads.
Traceability: FR-03/09/10/14/16/26–31; UJ-10–13; OPS-07–10; ARC M07–M10. DGR-001/002/006/007/008/011/020/024.
5  Authorization decision and acceptance tests
Evaluate: authenticate → identify requested action and resource → check public projection or active scoped grant → verify purpose, ownership/assignment, effective dates and status → check conflict and segregation rules → apply policy/coverage gate → allow minimum projection or deny safely → audit consequential action. API error must not disclose whether another person’s resource exists.
Test ID / trace
Scenario
Expected result
AT-01 / FR-03,24
User substitutes another case ID or calls hidden API
Deny; no existence/detail leak; log safe metadata.
AT-02 / FR-12,15
Public user requests availability or expert roster endpoint
Deny or omit field from public projection.
AT-03 / FR-19,30
Chapter officer reads certificate evidence
Deny; only assigned verifier, expiry enforced.
AT-04 / FR-20,26
Paid donor tries to become officer; applicant pays before approval
No grant or intent; record denied action.
AT-05 / FR-13,28
Author approves own answer; maker approves own reversal
Deny; independent reviewer required.
AT-06 / FR-23
Coordinator accesses unrelated jurisdiction or merges incompatible facts
Deny scope/merge; reason and human review.
AT-07 / FR-03,12
Expert revoked while queue open; stale token or job retries
Deny subsequent reads/writes; safely reassign.
AT-08 / FR-16,30
Export private service records for political use
Deny; only approved aggregate purpose.
AT-09 / FR-07,10
Search unpublished article/private thread title
No result, cache/index invalidation verified.
AT-10 / FR-31
Activate inactive state without readiness / second approval
Reject; show truthful availability.
Open decisions: exact appointing/review authorities, scope inheritance, emergency approval, recertification intervals and retention periods. DGR-001/006/011/019–024. Before live release: test role combinations, direct API/exports, background jobs, audit and revocation. No real data in prototype.
