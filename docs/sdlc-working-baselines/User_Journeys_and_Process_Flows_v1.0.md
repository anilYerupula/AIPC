# AIPC_User_Journeys_and_Process_Flows_v1.0.docx

> **Reference copy — extracted text, not a replacement for the original formatted document.** Source: [Google Drive working baseline](https://drive.google.com/file/d/1_sw_wWlvif56rOKLHUqCLjgPUmmAv5QN/view). Retrieved 21 December 2026. Tables, diagrams, formatting, pagination and embedded content may be altered or omitted by text extraction. The Drive document remains the authoritative editable baseline. This copy does not confer approval, production authorization or a change to current requirements.

---

PRODUCT DEFINITION  /  SOLUTION DESIGN
User Journeys and
Process Flows
Version 1.0  |  10 December 2026  |  Draft for project-team review
Defines how visitors, fellows, experts and authorized staff complete tasks through the proposed national AIPC platform. The journeys are designed for a Telangana-first pilot with configurable state and domain coverage; they do not imply production authorization.
1. Document control and operating model
Baseline
Design implication
BRD v1.0
Separate professional identity, fellowship, expert authorization and organizational authority; public service independent of political support.
PRD v1.0
Preserve FR-01–31 and their priorities; journeys elaborate functional behavior and exception handling.
Information Architecture v1.0
Use existing PUB, ACC, OPS and WF route identifiers. No default expert marketplace or public availability.
DGR v0.3
Unresolved approvals remain separate. Real payments, evidence processing, expert assignment and appointments are gated.
Journey catalogue
Page
Journey groups
2
UJ-01 Knowledge discovery; UJ-02 public question intake
3
UJ-03 Triage and clustering; UJ-04 expert response and publication
4
UJ-05 Case delivery, outcome and allowance; UJ-06 account creation
5
UJ-07 Verification and appeal; UJ-08 fellowship, payment and renewal
6
UJ-09 Expert authorization; UJ-10 professional contribution and champion recognition
7
UJ-11 Chapter and rollout; UJ-12 finance; UJ-13 privacy and grievance
8
State transitions, release tests and traceability
Notation: step tables are ordered process flows with explicit actor, transition and exceptions. UJ IDs and detailed workflow states are proposed design identifiers; existing FR and route IDs are unchanged. P0/P1/P2 follow PRD priorities.
2. Public discovery and intake
UJ-01 | Find reviewed professional guidance
Public visitor • PUB-01/02/03/05/06 • FR-04/05/06/07/18/31 • P1
Step / actor
Action and system transition
1 Visitor
Open home or domain; select topic, language and jurisdiction or search a question.
2 System
Check active coverage; return only approved, applicable knowledge. Show source, review date and scope.
3 Visitor
Read steps, checklist and official links; select helpful/not helpful or request further assistance.
Exceptions: No results, stale content or inactive region: explain limitation, show reviewed alternatives or intake/referral. No claim of eligibility or approval.
Acceptance: No login or payment required to read public content; no retired or unreviewed answer served as current.
UJ-02 | Submit a professional question
Public visitor or account holder • PUB-04, ACC-06 • FR-11/22/24/25/30 • P1
Step / actor
Action and system transition
1 Visitor
Describe the issue, relevant facts, jurisdiction and language. See service limits and privacy notice.
2 System
Validate fields, warn against unnecessary identifiers, suggest applicable reviewed answers; user may accept or continue.
3 Visitor
Submit a public-safe question anonymously where supported, or verify contact and sign in for private tracking.
4 System
Create case/reference; retain original privately, record consent and queue status; show next steps without guaranteed response time.
Exceptions: Urgent/high-risk requests: safe referral or expedited review, not a batch wait. Failed submission preserves permitted inputs; safe retry avoids duplicate case.
Acceptance: Fellowship is not required for public intake; other users cannot see the original question. Contact verification does not verify professional identity.
Public service boundary
Do not display a list of available experts, contact details or time commitments. Visitors submit a problem to AIPC; they do not book a particular individual. Public guidance remains separate from fellowship entitlements and political activity.
3. Question intelligence and expert knowledge
UJ-03 | Classify and consolidate
AI layer + domain coordinator • OPS-02/03 • FR-12/15/22/23/25/30 • P1/G
Step / actor
Action and system transition
1 System
Classify domain, jurisdiction, language, intent and risk; redact unnecessary identifiers and search current approved knowledge.
2 AI layer
Propose canonical questions for materially equivalent unresolved cases; preserve each original case ID and necessary context.
3 Coordinator
Review evidence, confidence and exceptions; accept, split or merge candidates with reason. Route urgent, sensitive or individual issues separately.
4 Coordinator
Assign approved in-scope expert using private availability and workload. If no qualified expert, record limitation/referral.
Exceptions: Never merge incompatible jurisdiction, material facts or risk. Low confidence routes to review. No disclosure of private identifiers in general cluster.
Acceptance: Each source case remains linked and isolated; scope is rechecked on reassignment; internal capacity is inaccessible publicly.
UJ-04 | Expert response, review and publication
Expert + reviewer + editor • OPS-04/05/06 • FR-07/12/13/18/24 • P1/G
Step / actor
Action and system transition
1 Expert
Open assigned redacted question or permitted private case, check scope and source context; draft guidance with citations and limits.
2 Reviewer
Check professional accuracy, applicability, risk, source validity and privacy. Return for revision or approve response.
3 System
Link approved answer version to eligible cases; deliver privately as applicable. Do not expose other requesters.
4 Editor
If reusable, anonymize and prepare canonical knowledge record; obtain separate publication approval; publish version, source, scope and review date.
Exceptions: Expert declines, licence expires or scope changes: reassign after check. If correction needed, retain prior version, retire stale public content and notify affected users as appropriate.
Acceptance: No unreviewed response published; case delivery and public publication are independent decisions. AI never approves regulated advice.
4. Case outcomes and account access
UJ-05 | Track response and resolution
Requester / fellow • ACC-02/06/10 • FR-11/21/24/25/30 • P1
Step / actor
Action and system transition
1 System
Notify verified requester of status or approved answer using permitted channel; display only their own case.
2 Requester
Read guidance and record outcome: understood, action completed, resolved, unresolved or referred (where applicable).
3 Requester
Ask reasonable clarification on the same issue; reopen if not resolved. Coordinator assesses new facts or changed scope.
4 System
Check applicable entitlement policy only for a genuinely new specialized case; make deduction and case reference visible.
Exceptions: Proposed five new specialized cases per fellowship year; do not deduct ordinary retrieval or same-case clarification. Quota exhausted: explain approved options without blocking independent public service.
Acceptance: Answer delivery does not imply resolution. No duplicate debit on retries; unresolved cases can be recorded and reopened within policy.
UJ-06 | Create account and recover access
Visitor / registered professional • ACC-01/02/03/10 • FR-02/03/05/08/30 • P0/P1
Step / actor
Action and system transition
1 Visitor
Choose sign-in from fellowship or private case tracking; see purpose notice. Submit approved contact identifier.
2 System
Send OTP; enforce expiry, attempts and throttling. Verify contact; safely return to intended page.
3 User
Complete optional professional profile with one or more professional roles, experience, location and language; set visibility/preferences.
4 System
Create or resume single account, with independent contact, professional and fellowship statuses.
Exceptions: Expired/incorrect OTP, duplicate identity or lost contact: explain retry or recovery; deny access to other account data.
Acceptance: Free account is distinct from verified professional and paid fellow; public browsing remains open. Restricted routes require authorization beyond authentication.
5. Professional verification and fellowship
UJ-07 | Verify eligibility and handle exceptions
Applicant + verifier • ACC-03/04, OPS-01 • FR-05/19/30 • P1/G; DGR-005/015/018
Step / actor
Action and system transition
1 Applicant
Declare profession/experience; select supported issuer, registry, approved DigiLocker or manual experience route; give specific consent.
2 System
Request minimum evidence or permitted reference; temporary restricted processing only.
3 Verifier
Validate attributes and identity match; record method, outcome, reference if permitted, date and review status; apply approved eligibility policy.
4 System
Communicate approved, needs evidence or rejected with reason; enable appeal and alternative evidence. Delete temporary evidence under approved schedule.
Exceptions: Legacy records unavailable or issuer offline: offer manual alternative; do not infer fraud. Appeal goes to authorized reviewer; expired credentials are distinct from unverifiable.
Acceptance: Eligibility approval precedes payment; no retained certificate copies; contact, credential and expert authorization statuses independent.
UJ-08 | Join, pay and renew fellowship
Eligible applicant / fellow + payment service • ACC-05/07, OPS-09 • FR-20/21/28 • P1/G; DGR-004/008/016
Step / actor
Action and system transition
1 Applicant
After eligibility approval, review versioned terms: ₹1,000 for two years; benefits and exclusions. Confirm and initiate authorized payment.
2 System
Create transaction; show pending until verified settlement. Do not rely on client redirect as proof.
3 System
On verified settlement, activate one term, issue membership ID/certificate and receipt; record validity and entitlement policy.
4 Fellow
View expiry; renew under then-applicable terms and checks. On expiry, remove paid entitlements only; preserve independent statuses.
Exceptions: Failure/pending/duplicate callback: reconcile, do not create duplicate term; disputed or erroneous payment routes to authorized correction. Routine non-refund policy remains subject to approval and law.
Acceptance: Payment blocked before eligibility; no automatic Congress enrollment; real payments disabled until authorized; sandbox uses synthetic data.
6. Expert and professional participation
UJ-09 | Authorize and manage experts
Professional + authorized domain reviewers • OPS-03/04/05 • FR-12/13/15/19/30 • P1/G; DGR-019–024
Step / actor
Action and system transition
1 Professional
Opt in or accept invitation to contribute knowledge; declare domain, specialization, experience and private availability.
2 Reviewer
Verify relevant professional attributes and licence/practice status where required; assess competence, scope, jurisdiction and conflicts.
3 Authorized panel
Approve, request evidence or decline with reason; record decision, expiry/review triggers and permitted scope.
4 Expert/coordinator
Expert sets availability or pauses. Coordinator assigns only authorized work; review or revoke when status changes.
Exceptions: Non-fellow participation and effect of fellowship expiry remain DGR decisions. No assignment if required credentials expired, unavailable or suspended; complaint triggers independent review.
Acceptance: Expert role is not conferred by payment, office or verification alone. Neither public pages nor public APIs expose availability or workload.
UJ-10 | Contribute and recognize professional service
Verified professional / volunteer + reviewer • ACC-08/09, OPS-08, PUB-08/12 • FR-09/10/14/27/30 • P2 except events P1
Step / actor
Action and system transition
1 Professional
Voluntarily indicate interests in mentoring, knowledge contribution or approved community activities; set preferences.
2 Coordinator
Offer defined tasks or events; professional accepts or declines. Record agreed responsibility and completion.
3 Reviewer
Review documented service, quality and consent for recognition; human decision; separate from expert scope or office appointment.
4 Professional
See own contribution history and adjust availability or withdraw from future tasks; public recognition only if consented and approved.
Exceptions: Moderate abuse and grievance reports; private community content not indexed; participation withdrawal does not revoke unrelated fellowship or verification.
Acceptance: No automated political profiling, influence ranking or use of confidential service requests for recruitment; donation does not confer role.
7. Institutional operations and safeguards
UJ-11 | Manage chapters and state activation
Scoped officer + national admin • PUB-11, OPS-07/10 • FR-05/26/31 • P1/G; DGR-001/006/013
Step / actor
Action and system transition
1 Officer
Submit proposed chapter, domain affiliation or role change; supply authorized charter/readiness evidence.
2 Admin
Review geographic and domain scope, overlap, conflicts and appointment authority. Record approval or return.
3 Admin
Activate permitted configuration only after readiness checks: experts, reviewed local content, language, capacity and authorized operations.
Exceptions: Inactive states show accurate coverage/referral; no automatic adjacent-state activation.
Acceptance: Scope enforced on views/actions; donor status grants no permission; one application across states.
UJ-12 | Reconcile payments and disputes
Finance maker/checker • OPS-09, ACC-07 • FR-21/28/29 • P1/G; reserve P2/G
Step / actor
Action and system transition
1 Maker
Match settlement, receipt and ledger category against authorized parent account; flag mismatch or dispute.
2 Checker
Independently review correction/reversal and supporting record; approve or reject with reason.
3 System
Record immutable transaction history, issue appropriate receipt/correction, report to treasury; reserve report only, no investment action.
Exceptions: Unknown source, duplicate or failed activation: hold for review and approved correction; do not treat contribution as authority.
Acceptance: Finance role cannot view service cases; adjustments auditable; no real collections without authorization.
UJ-13 | Privacy, grievances and access
Requester + scoped reviewer • PUB-10, ACC-10, OPS-10 • FR-03/13/30 • P0/G
Step / actor
Action and system transition
1 User
Submit grievance or privacy request via appropriate authenticated or public-safe route.
2 Reviewer
Verify identity only as needed; restrict access, route complaint independently, record response and applicable retention action.
3 System
Notify requester of outcome, appeal path and status; audit actions and deletion events.
Exceptions: Unauthorized request denied; incident escalated to designated security owner; legal hold handled under approved policy.
Acceptance: No cross-user data exposure; no political export or blanket administrative access.
8. Process states and prototype validation
State model (proposed detail; PRD § membership and service workflows)
Entity
Transitions / control
Case
Submitted → triage → knowledge match or review → assigned → response review → delivered → closed/reopened/referred. Outcome recorded independently; urgent/sensitive bypass routine grouping.
Cluster
Candidate → coordinator confirmed/split/merged → assigned → reviewed → linked response. Original case links preserved; reasons logged.
Knowledge
Draft → review → approved → published → corrected/retired. Publication separate from private answer approval.
Verification
Pending → needs evidence / verified by attribute / rejected → appeal or expiry where applicable. Temporary evidence deletion logged.
Fellowship / payment
Eligible → payment pending → active → expired/suspended/cancelled. Payment initiated → pending → settled/failed/reversed/disputed. Separate lifecycles.
Expert
Applicant → reviewing → approved scope → paused/suspended/revoked/expired. Recheck eligibility before assignments.
Wireframe and requirements traceability
Wireframe
Journeys / verification focus
WF-01–03
UJ-01/02: public search, intake, safe referral, stale content, no login/paywall for public guides.
WF-04–06
UJ-05–08/13: OTP, fallback verification, pending payment, quota, own case and privacy.
WF-07–08
UJ-03/04/09: incompatible clusters, internal availability, approved answer and correction.
WF-09–10
UJ-10–13: voluntary activity, scope isolation, reconciliation, admin review.
Design exit criteria
Demonstrate happy paths and failures with synthetic identities and sandbox payments; test mobile/keyboard navigation, English/Telugu layout readiness, role-denied screens, no duplicate activation/debit, privacy-safe logs and no cross-case leakage. FR-01 legacy audit and FR-17 deferred native app are not end-user journeys; validate separately. Quantitative service targets, actual expert capacity and policy gates remain open.
Sources: AIPC_BRD_v1.0.docx §§2–7; AIPC_PRD_v1.0.docx functional/non-functional tables and release plan; AIPC_Information_Architecture_v1.0.docx route inventory and WF mapping; AIPC_Leadership_Decision_Register_v0.3.docx DGR-001–024. All dated 10 December 2026 working baselines.
