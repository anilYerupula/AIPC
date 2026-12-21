# AIPC_Information_Architecture_v1.0.docx

> **Reference copy — extracted text, not a replacement for the original formatted document.** Source: [Google Drive working baseline](https://drive.google.com/file/d/1K3OAwNcq5sOL3nFRHVnAwGERUwrOGfH4/view). Retrieved 21 December 2026. Tables, diagrams, formatting, pagination and embedded content may be altered or omitted by text extraction. The Drive document remains the authoritative editable baseline. This copy does not confer approval, production authorization or a change to current requirements.

---

PRODUCT DEFINITION  /  SOLUTION DESIGN
Information Architecture
Document
National digital platform • Public website and role-based workspaces
Version 1.0 | Draft working baseline | 10 December 2026
1  Purpose and design boundary
This document translates the BRD and PRD v1.0 into a proposed navigation hierarchy, route inventory, content model and screen boundaries. It supports wireframes and a synthetic-data prototype, not authorization for live processing, payment or regulated services.
Control
Working definition
Source baseline
AIPC_BRD_v1.0.docx §§1–7; AIPC_PRD_v1.0.docx §§1–10; AIPC_Leadership_Decision_Register_v0.3.docx.
Scope
Responsive national web application; initial Telangana service pilot. Candidate law and entrepreneurship domains. Other states/domains activate only when ready.
User experience
Open reviewed knowledge; institutional question intake; separate fellowship application; scoped internal workspaces.
Exclusions
No default expert directory or booking, public expert availability, Congress enrollment, guaranteed government benefits, donor-based authority or political reuse of service records.
Status
Proposed information architecture; not signed off. Route names, priorities and labels are design choices. Policy gates remain in DGR.
Document map
2 Public sitemap  •  3 Member and applicant workspace  •  4 Internal workspaces  •  5 Taxonomy and content  •  6 Navigation and service flows  •  7 Prototype and traceability
Navigation principle
One account, independent role assignments and one national website. Public users see service-oriented navigation; authenticated users see their own workspace and only the additional roles they are authorized to perform. AIPC’s Indian National Congress affiliation remains transparent.
2  Public sitemap
Proposed primary navigation: Home | Knowledge | Professional Assistance | Schemes & Compliance | Domains | About & Leadership | Events | Fellowship | Help. Search and sign-in are persistent utilities. On mobile, group secondary links in the menu; do not require login to read public guides.
Page / route (proposed)
Purpose and child content
PRD
PUB-01  /
Home: search, task shortcuts, featured reviewed guides, domain entry, affiliation, pilot coverage.
04, 06, 31
PUB-02  /knowledge
Browse/search guides and reviewed answers; topic, language, jurisdiction filters.
06, 18
PUB-03  /knowledge/{slug}
Guide or answer: scope, steps, sources, review date, related content, unresolved-question CTA.
06, 07, 13
PUB-04  /assistance
Explain institutional process and limits; intake, suggested reviewed answers, safe referral.
11, 22–25
PUB-05  /schemes
Scheme/compliance index → detail with eligibility checklist, documents, official links and dates.
06, 18
PUB-06  /domains/{slug}
Domain index → domain landing; guides, reviewed answers, public events, coverage.
05, 06, 14, 31
PUB-07  /about
Mission, party affiliation, leadership, approved institutional structure and public initiatives.
04, 26
PUB-08  /events
Public approved events → detail and consented participation.
14
PUB-09  /fellowship
Fee ₹1,000 / 2 years, eligibility, approved benefits/limits, application CTA.
08, 19–21
PUB-10  /help
FAQ, contact, grievance, privacy requests, accessibility and service limitations.
30
PUB-11  /chapters
Approved public chapter information and institutional contact channels; no private rosters.
26
PUB-12  /community
Only explicitly approved public previews; no private thread titles or replies. Later.
09, 10
Footer: privacy notice, terms, grievance, accessibility, official links and affiliation. No default public expert listing or booking route. Approved expert attribution may appear on published guidance with consent.
3  Account, verification and fellowship
Private navigation after sign-in: Overview | My profile | Verification | Fellowship | My requests | Receipts | Contributions | Privacy & help. A free account does not confer fellowship or expert status. Hide unavailable features or explain why they are unavailable.
Screen / route
Content and access boundary
PRD
ACC-01  /sign-in
OTP, resend, recovery, errors; return to intended page. Contact verification is not professional verification.
02, 03
ACC-02  /account
Overview: own application/status, request updates and next action; no public rankings.
08, 24
ACC-03  /account/profile
Own profession, experience, affiliations, optional languages; privacy controls.
05, 08
ACC-04  /account/verification
Choose approved issuer/registry, DigiLocker or alternative evidence route; consent, status, appeal.
19, 30
ACC-05  /account/fellowship
Eligibility decision, terms and fee; payment only after approval; payment status, ID/certificate, expiry and renewal.
20, 21
ACC-06  /account/requests
Own case list, new request, status and approved response; follow-up, outcome, reopen/referral.
11, 24, 25
ACC-07  /account/receipts
Own receipt/transaction history and dispute request; no banking credentials.
21, 28
ACC-08  /account/contributions
Opt-in interests, completed activities, mentoring, withdrawal; later increment.
27
ACC-09  /account/community
Approved groups, threads and moderation reporting; later increment.
09, 10
ACC-10  /account/privacy
Communication controls, privacy request, grievance and account recovery links.
30
Membership state presentation
Unverified → under review / needs evidence → approved / rejected with appeal → payment pending → active → expired/suspended. Show verification and fellowship as separate status indicators. Failure or duplicate payment must not create a second active term. Five specialized cases per fellowship year is a demo-only policy; public knowledge and same-case clarifications do not consume it. See DGR-004/014/016.
4  Internal operational workspaces
A role switcher appears only for granted roles. Internal route groups are protected by server-side authorization, not just menu visibility. Role names are functional proposals, not automatic organizational appointments.
Workspace / route
Views and responsibilities
PRD
OPS-01  /ops/verification
Verifier queue, evidence review, attribute results, appeal and deletion event. Restricted temporary evidence.
19, 30
OPS-02  /ops/intake
Coordinator triage, risk, jurisdiction, knowledge match, cluster candidate review, split/merge with reason.
22–25
OPS-03  /ops/experts
Authorized expert registry, scope, licence/review status, internal availability, assignment and workload.
12, 15
OPS-04  /expert
Assigned redacted cluster or private case, sources, draft guidance, submit for review; own availability.
12, 13
OPS-05  /ops/review
Professional review, accuracy/scope check, revisions, privacy clearance and response approval.
13, 24
OPS-06  /ops/content
CMS source records, draft, publish, translation, correction, retirement; separate publication approval.
07, 18
OPS-07  /ops/organization
Geo/domain configuration, scoped appointments, chapter activity and coverage.
05, 26, 31
OPS-08  /ops/participation
Opt-in contributions, human recognition review, events, moderation; later where applicable.
09, 14, 27
OPS-09  /ops/finance
Authorized payments, settlement, receipts, disputes, maker/checker; reserve reporting later.
28, 29
OPS-10  /ops/admin
Role grants, policy configuration, state activation, audit, privacy and aggregate reporting.
03, 16, 30, 31
Visibility controls
Experts see assigned redacted material only; coordinators see scoped queues; chapter officers see approved activities and aggregates. Finance sees authorized transactions, not advice records. No public expert availability, private case data, credential evidence or internal workload. Separate audit/security access; no blanket admin visibility.
5  Taxonomy and content architecture
Use independent facets rather than a single rigid professional hierarchy. Domain labels and final official counts remain unresolved; do not hard-code 14, 18 or 25 as the required number.
Facet
Purpose / example
Control
Professional domain
Law; entrepreneurship (candidate pilot).
Configurable taxonomy
Specialization / role
E.g., business registration guidance; professional roles may be multiple.
FR-05; reviewed labels
Geography
Country → state → district/city → locality. Distinguish administrative geography from organizational unit.
FR-26/31
Jurisdiction
Applicable authority/rules; separate from user residence.
FR-06/22/23
Content type
Guide, reviewed answer, scheme, event, notice, policy.
FR-06/07/14/18
Language
English/Telugu pilot proposal; reviewed consequential translations.
NFR-07
Audience / status
Public, own-account, scoped role; draft, approved, stale, retired.
FR-03/07/30
Content template inventory
Type
Required fields / presentation
Reviewed guide
Title, summary, domain, jurisdiction, steps, prerequisites, official links, reviewer attribution if permitted, version and review date.
Reviewed answer
Canonical question, scope/exclusions, answer, sources, jurisdiction, version, reviewer, correction history; no original requester identifiers.
Scheme/compliance
Eligibility guidance, checklist, deadlines where verified, official application route, source/date; authority makes final decision.
Event / notice
Title, organizer, date, location or online details, public access rules and consented registration.
Case / cluster (private)
Case ID, redacted summary, context, jurisdiction, risk, state, linked cluster/answer version; original cases isolated.
Search indexes only approved public content by default. Private search is scoped to the authenticated actor. Stale or retired knowledge cannot be returned as current guidance; route to review or an honest limitation.
6  Navigation behavior and service flows
A. Public knowledge and unresolved question
Home/search → approved guide or reviewed answer → helpful? If yes, optional feedback. If no, submit a problem through institutional intake. Public-safe anonymous intake is supported; private reply and tracking require suitable authentication. No paid membership requirement for public assistance.
B. Internal question consolidation
Intake → source retrieval and AI classification/redaction → existing reviewed answer OR candidate cluster/private case → coordinator confirms safe equivalence → scoped expert drafts guidance → professional/quality review → private delivery → outcome feedback. Optional publication is a separate anonymization and editorial approval step. Urgent cases bypass batching; incompatible facts or jurisdictions never auto-merge.
C. Fellowship
Public fellowship page → account/OTP → profile → verification and consent → eligibility decision → approved payment → settlement → active term and receipt. Failed provider leads to alternatives, not automatic rejection. Payment failure leaves approved/unpaid state; appeal and disputes have visible routes.
D. Professional contribution and internal roles
Account → voluntary contribution interest → authorized human assessment → approved professional service role → scoped workspace. Expert authorization is a separate domain-specific review; a donor, fellow or chapter officer is not automatically an expert. Champion recognition is based on voluntary professional service, not political influence scores.
Navigation situation
Required behavior
No results / stale knowledge
Explain limitation, suggest relevant reviewed sources or intake; do not fabricate.
Inactive state/domain
Display accurate coverage and available alternatives; no false availability promise.
Unauthorized route / expired session
Deny protected content, prompt sign-in as appropriate; preserve safe return destination.
Form failure / incomplete data
Accessible inline errors, preserve permitted inputs, safe retry and reference ID.
No expert / unsafe request
Honest referral or limitation; urgent cases do not wait for cluster volume.
Case delivered but unresolved
Show separate delivery and outcome; enable permitted follow-up/reopen.
7  Prototype scope and traceability
The first integrated prototype should demonstrate complete workflows using synthetic data. The screen IDs below are proposed wireframe work packages; several route states can share one layout.
Wireframe package
Route references
PRD mapping
WF-01 Home and domain
PUB-01/06
04–06, 31
WF-02 Knowledge and schemes
PUB-02/03/05
06/07/18
WF-03 Assistance intake
PUB-04, ACC-06
11, 22–25
WF-04 Fellowship and sign-in
PUB-09, ACC-01/03/04
02, 08, 19
WF-05 Eligibility/payment
ACC-05/07
20/21/28
WF-06 Account and case tracking
ACC-02/06/10
08/24/30
WF-07 Cluster coordinator
OPS-02/03
12/15/22/23
WF-08 Expert and publication review
OPS-04/05/06
07/12/13/18
WF-09 Organization and participation
PUB-11, OPS-07/08
14/26/27
WF-10 Finance and admin
OPS-09/10
03/16/28–31
Design acceptance checklist
Every primary journey has a starting page, accessible navigation, success and exception states, role boundary and FR mapping. Review mobile and desktop; keyboard access and error feedback; English/Telugu layout readiness; public vs private indexing; no exposure of expert hours, credentials or other users’ cases. Confirm mock transactions and synthetic identities only.
Dependencies and open decisions
DGR-004/014: benefits and allowance; 005/015: verification; 006/013: organization and rollout; 008/016: collections/disputes; 009/019–024: expert operations; 011: privacy. These gate live activation, not this design. FR-01 legacy inventory remains a prerequisite for migration decisions; no legacy routes are assumed approved. FR-17 native app is deferred. Detailed role matrix, user journeys, physical data model and technical architecture follow separately.
Source control: BRD v1.0 §§3–7; PRD v1.0 §§2–10; DGR v0.3. Route and screen IDs in this document are new design identifiers, not replacements for existing FR IDs.
