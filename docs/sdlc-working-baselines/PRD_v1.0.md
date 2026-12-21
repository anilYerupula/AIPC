# AIPC_PRD_v1.0.docx

> **Reference copy — extracted text, not a replacement for the original formatted document.** Source: [Google Drive working baseline](https://drive.google.com/file/d/1Qmz1wuTmbXkqRuHIh7bZixpZiJf6l8UZ/view). Retrieved 21 December 2026. Tables, diagrams, formatting, pagination and embedded content may be altered or omitted by text extraction. The Drive document remains the authoritative editable baseline. This copy does not confer approval, production authorization or a change to current requirements.

---

PRODUCT DEFINITION  /  SOLUTION DESIGN
Product Requirements
Document
Functional specification, logical architecture, workflows and acceptance criteria
Version 1.0  •  10 December 2026  •  Draft working baseline for project-team review
Prepared for the All India Professionals’ Congress (AIPC) national digital platform. No signature, funding authorization, deployment approval or production implementation is implied.
1  Product definition
The AIPC platform is an accessible professional knowledge and assistance service with distinct fellowship, credential verification, internal expert knowledge operations and institutional administration. It uses AI to classify, retrieve and consolidate questions, not to sell access to experts or substitute for regulated human judgment. This PRD implements the BRD v1.0 working baseline.
Release notation
Code
Meaning
P0
Foundation / prototype and production safety prerequisites.
P1
Proposed initial Telangana pilot capability; live release subject to gates.
P2
Later increment; demonstrate in mockups only if useful.
G
Real-world activation requires separate authorization; see DGR.
Acceptance
Each FR includes a testable minimum behavior; detailed test datasets and thresholds follow in QA.
Contents
2 Logical architecture and users  •  3 Public experience and identity  •  4 Verification and fellowship  •  5 Question intelligence  •  6 Expert operations and content  •  7 Community, organization and finance  •  8 Access and data  •  9 Non-functional requirements  •  10 Prototype, releases and traceability
Superseded design assumptions
FR-08 originally envisaged free membership; free accounts remain, but formal fellowship is ₹1,000 for two years after eligibility. FR-11/12 now use institutional intake and internal consolidated expert assignment rather than an individual consultation marketplace. Public expert availability is explicitly excluded. FR-17 native app deferred. Original FR identifiers preserved; new requirements appended. See BRD source register for source identifiers.
2  Logical architecture and user experiences
Layer / module
Responsibilities
Public experience
Homepage, affiliation, domains, guides, scheme navigation, assistance intake, membership information, grievance support.
Identity & fellowship
OTP, privacy, professional profile, provider-neutral verification, membership term, entitlement, receipts.
Question intelligence
Case intake, redaction, retrieval, clustering, confidence, risk, jurisdiction, routing and human review.
Expert knowledge
Internal registry and availability, consolidated assignments, answer review, approved reusable knowledge and revision.
Professional participation
Opt-in volunteering, mentoring, moderated community, events and contribution recognition.
Organization & finance
Geography/domain matrix, approved roles, ledger, receipts, reconciliation and designated reserve reporting.
Institutional administration
Content, moderation, quality, grievances, access, configuration, audit and aggregate metrics.
Shared services
Identity/authorization, workflow, search, notifications, versioned policy, consent, audit, integration adapters.
Logical service relationships
Public web / authenticated workspaces → application modules → shared authorization, workflow and audit → controlled data stores and integration adapters. External providers: OTP, approved verification issuers/registries, payment gateway and bank reconciliation, approved AI and official knowledge sources. No vendor or hosting decision is implied. Service boundaries precede technology selection.
User roles
Public visitor; free account; applicant; active fellow; invited/approved expert; mentor/volunteer; approved professional champion; chapter officer; domain coordinator; verifier; editor/reviewer; finance maker/checker; institutional administrator; security/privacy administrator. Role assignment is independent of membership and donation status. Privilege is scoped by function, organization and case assignment.
Navigation baseline
Public: Home / Knowledge / Professional Assistance / Schemes & Compliance / Domains / About & Leadership / Events / Fellowship / Help. Private: My account, verification, fellowship, cases, receipts and opt-in contributions. Role workspaces: expert queue, domain review, chapter operations, finance, content and administration.
3  Public experience and account foundation
FR / priority
Required behavior
Acceptance criterion
FR-01 P0
Inventory existing sitemap, defects, assets, data and authorized migration candidates.
Audit records routes, ownership, defects and migration decisions; no unauthorized access.
FR-02 P0
Reliable OTP sign-in, resend, expiry, throttling and recovery; distinguish verified contact from identity.
Expired/invalid OTP rejected; retry state explained; successful login redirects once to intended screen.
FR-03 P0
Enforce least privilege, secure authentication, audit, backup and admin controls.
Unassigned user denied restricted API and page; actions logged; restore tested.
FR-04 P0
Responsive, accessible public interface, clear affiliation and navigation; no forced fellowship.
Visitor accesses guides without login; mobile keyboard/navigation and accessibility tests pass.
FR-05 P1
Configurable profession → specialization → role; multiple domain affiliations; separate geography and employment.
Admin adds taxonomy entry without deployment; user can select multiple roles; no degree-only restriction.
FR-06 P1
Searchable actionable guides, prerequisites, official links, jurisdiction, reviewer and date.
Guide displays source, scope, steps and current review state; expired guide flagged/unpublished.
FR-07 P1
CMS draft, review, approve, version, retire; source and link checks.
Unauthorized author cannot publish; approved versions retrievable; retired content not served as current.
FR-18 P1
Curated source discovery and ingestion; provenance and human review before publication.
Unreviewed AI/source draft not publicly accessible; source and version retained.
Public knowledge experience
Search → domain or guide → source-backed steps → related reviewed answers → submit unresolved question. Do not require paid membership to read public information. Requests for sensitive individual assistance use private intake, not an indexed forum.
4  Professional verification and fellowship
FR / priority
Required behavior
Acceptance criterion
FR-08 P1
Free account and private professional profile; separate status from paid fellowship.
Free account shows no fellowship badge; profile visibility and communication preferences respected.
FR-19 P1/G
Provider-neutral verification: approved DigiLocker/NAD, issuer/registry checks, manual experience review; no permanent document retention.
Applicant can choose alternative method; failed provider does not imply fraud; reviewer records result and evidence deletion event.
FR-20 P1/G
Eligibility decision before ₹1,000 payment; activate two-year fellowship after successful verified settlement event.
Unapproved applicant cannot pay; duplicate callbacks do not create duplicate term; expiry is recorded and visible.
FR-21 P1/G
Versioned entitlements, renewal, membership ID/certificate, receipt and dispute workflow. Five new specialized cases/year is demo assumption.
Free retrieval not deducted; clarification stays in same case; expiry removes paid entitlements only; reversal preserves audit.
Membership workflow and exceptions
Create free account → contact verification → declare professional background → select verification route and consent → review → approve / request information / reject with appeal → authorized payment → reconcile and activate → certificate and receipt → renewal or expiration. Payment failure leaves application approved but unpaid; duplicate or erroneous payments route to finance correction. No guarantee of positions, private consultations, employment or grants.
Independent state lifecycles
Entity
Illustrative states
Verification
Pending / needs evidence / verified by attribute / rejected / appealed / expired where applicable
Fellowship
Eligible / payment pending / active / expired / suspended / cancelled
Expert authorization
Applicant / reviewing / approved scope / paused / suspended / revoked / expired
Payment
Initiated / pending / settled / failed / reversed / disputed
State transitions require authorized actors and audit. Preserve previous entitlement terms by policy version. No automatic Congress enrollment or expert authority after payment.
5  Question intelligence and assistance
FR / priority
Required behavior
Acceptance criterion
FR-11 P1
Contextual assistance intake from public guides or account; anonymous/public-safe intake and verified contact for private response.
User can submit problem without paid fellowship; private tracking requires suitable authentication; no public disclosure of submitted text.
FR-22 P1
Classify topic, jurisdiction, language, risk and intent; redact unnecessary identifiers; retrieve approved knowledge.
Test cases show source/version and risk label; low confidence or high risk routes to review, not fabricated answer.
FR-23 P1
Detect duplicate/semantic equivalents and prepare consolidated clusters for human confirmation.
Coordinator can split/merge with reason; each original case linked; conflicting jurisdiction, material facts or risk cannot auto-merge.
FR-24 P1
Track case state and approved answer delivery; maintain separate user outcomes and follow-ups.
One approved general answer may notify multiple users privately; no recipient sees another user’s case; user may mark unresolved or reopen.
FR-25 P1
Manage entitlement accounting and urgent/sensitive/exception pathways.
Existing knowledge and same-case clarification do not debit new case allowance; urgent cases bypass batch wait; referral if no authorized expert.
Routing and response contract
Intake → retrieval and classification → reviewed knowledge sufficient? If yes, present cited answer and invite clarification. If not, create candidate cluster or private case. Internal reviewer validates scope and redaction; expert responds; quality reviewer approves; publish only after separate anonymization and approval. User-specific advice remains private and human-reviewed. AI-generated adaptations cannot add unsupported legal, medical or financial conclusions.
Case lifecycle
Received → triaged → matched to reviewed knowledge OR awaiting cluster review → assigned → expert response → quality review → delivered → user outcome recorded. Exception states: needs details, referred, no capacity, rejected unsafe request, reopened, closed. Capture outcome as resolved / unresolved / referred / unknown independently of delivery.
6  Internal expert and knowledge operations
FR / priority
Required behavior
Acceptance criterion
FR-12 P1/G
Internal expert registry, scope, availability, assignment and delegation; domain coordinator review.
Only approved in-scope, available experts receive assignments; delegation rechecks scope and records history; no public availability field or API.
FR-13 P1
Review answer accuracy, source, jurisdiction, risk, privacy and publication suitability; correction and escalation.
Unapproved response not published; correction version retained and affected users notified when appropriate.
FR-15 P1
Internal workload and quality reports by role scope.
Coordinator sees authorized queue, age and capacity; visitors and patrons cannot see hours, pending work or rankings.
FR-16 P1
Aggregate service and membership analytics; outcome evidence with denominator and missing data.
Verified professional, active fellow, answered and user-resolved counts separate; no political profiling or individual service record export to political users.
Expert approval and contribution
Professional verification → expert application/invitation → domain-specific evidence and licence where applicable → independent human review → scoped authorization → internal availability → periodic and event-triggered review. Non-fellow expert participation is supported in design but activation is gated. Regulated advice requires current applicable credentials and approved service scope. Pause, suspend or revoke authorization immediately when required.
Knowledge object lifecycle
Draft → expert validation → editorial/privacy approval → published version → periodic review → corrected / retired. Attach source references, jurisdiction, domain, effective date, review deadline, author/reviewer IDs and permitted audience. Keep individual case details outside published articles. If a source expires or rules change, mark affected answers stale and route to review.
Expert visibility boundary
Public may see approved guidance and consented attribution only; there is no default public directory or appointment booking. Internal availability, verification evidence, workload and case details are never public. Domain officers receive only operational data necessary to coordinate authorized cases.
7  Community, organization and financial operations
FR / priority
Required behavior
Acceptance criterion
FR-09 P2
Moderated professional discussions and groups with participation controls.
Member-only threads restricted; users report content; moderator resolves or escalates.
FR-10 P2
Public previews only for explicitly public approved content.
Private titles, case details and member replies excluded from indexing.
FR-14 P1
Publish approved public events, learning sessions and notices; manage consented participation.
Opted-out users not sent optional notices; public events not conditioned on political support.
FR-26 P1/G
Independent geographic/domain structure, chapter charter status and scoped appointments.
Officer sees authorized jurisdiction only; overlapping roles resolved by explicit scope; donation creates no role.
FR-27 P2
Voluntary contribution profiles, mentoring, service records and champion recognition via human review.
Opt-in/withdrawal supported; no inference of political influence from credentials or service requests.
FR-28 P1/G
Authorized payment integration, transaction IDs, receipts, donor checks, settlement matching and audit.
Sandbox success/failure/duplicate events tested; real collection blocked until authorized; maker/checker for adjustments.
FR-29 P2/G
Separate ledger categories, approved budget/reserve reporting and reconciled export to treasury.
Reserve reporting has no autonomous investment action; donor cannot grant permissions; reports match ledger.
Financial boundary
Payment provider and authorized Congress treasury control actual fund settlement and investment. AIPC records transactions and permitted accounting designations. No live corporate, foreign-source or ambiguous contributions until finance/legal policy permits; no tax-deductibility claim without approval. Refund/reversal and dispute workflow remains available even under non-routine-refund policy.
8  Access control and conceptual data model
FR / priority
Required behavior
Acceptance criterion
FR-30 P0/G
Purpose-specific privacy controls, grievance request, retention/deletion, restricted audit and incident handling.
Evidence expiry/deletion verified; requester cannot access another person’s case; access requests logged; no service-data political export.
FR-31 P1
State/domain service activation configuration with coverage/readiness controls.
Inactive area shows accurate availability or referral; activation requires authorized review; no separate app per state.
FR-17 P2
Defer native mobile app; support responsive web and future notification APIs.
Mobile web critical flows usable; no dependence on native app for initial release.
Permission boundaries
Actor
Allowed scope / explicit denial
Public / account / fellow
Public knowledge; own private cases, profile, receipt/entitlements as applicable. No other case or credential records.
Expert / coordinator
Assigned redacted material and scoped queues; no unrelated case records or donor data.
Verifier / reviewer
Only necessary verification or content review evidence; no export or unrelated processing.
Chapter / domain officer
Scoped activities and aggregate service reports; no automatic access to credentials, confidential cases or individual donor records.
Finance maker / checker
Authorized transaction and eligibility records; no expert or service-case access by finance role.
Admin / security
Scoped administrative duties, MFA, logged emergency access; no blanket unrestricted data access.
Conceptual entities (not physical ERD)
Person/Account → ProfessionalProfile → VerificationCheck; Account → FellowshipTerm → EntitlementPolicy/Usage; Account → ExpertAuthorization → Availability/Assignment; Case → ClusterMembership → Cluster → ReviewedAnswer → KnowledgeVersion; Account → RoleAssignment → OrgUnit/Domain; Transaction → Receipt/Reconciliation; ContributionRecord; Consent/PrivacyRequest/AuditEvent. Separate restricted evidence processing from persistent verification metadata. Store geography and organizational units separately; support multiple affiliations.
9  Non-functional requirements and release tests
NFR
Proposed verification / acceptance
NFR-01 Security
Threat model; MFA for privileged roles; server-side scoped authorization; encryption in transit/at rest; secrets management; dependency scanning. No unresolved critical or high-risk findings without authorized disposition.
NFR-02 Privacy
Data inventory and purpose/retention policy; consent and access review; no permanent certificate copies; deletion includes temporary storage/provider copies subject to approved obligations. Test access isolation.
NFR-03 AI safety
Evaluate classification, unsafe merge rate, source faithfulness, redaction and escalation on expert-labeled cases; high-risk cases never receive unreviewed personalized advice. Define quantitative release thresholds before live launch.
NFR-04 Performance
Proposed p75 mobile LCP ≤2.5s, INP ≤200ms, CLS ≤0.1 on representative devices/network; measure actual pilot load and tune. No national capacity claim.
NFR-05 Accessibility
Proposed WCAG 2.2 AA target; manual keyboard, screen-reader, contrast, form error and mobile checks.
NFR-06 Reliability
Proposed 99.9% monthly service availability target; define RPO/RTO after operational assessment; restore drill and idempotent transaction test before pilot.
NFR-07 Localization
English/Telugu pilot proposal; language-ready layout, reviewed translations for consequential guidance; no unsupported auto-translation of legal advice.
NFR-08 Audit/observability
Trace case and transaction IDs, queue age, failures, model/source versions and privilege changes; redact logs; alerts and runbooks before live service.
NFR-09 Maintainability
Versioned policy, taxonomy and feature activation; documented APIs, automated regression and rollback; no hard-coded five-case entitlement.
Critical negative tests
Attempt direct access to another user’s case, public expert availability, donor-to-role escalation, unverified payment, duplicate settlement, cross-jurisdiction clustering, stale source answer and unpublished article. All must fail safely or route to authorized review. Use synthetic fixtures until real processing is approved.
10  Prototype, release plan and traceability
Increment
Proposed output / exit condition
Design prototype
Public home, domain, guide, intake, membership/verification, simulated payment, fellow workspace, case tracking, internal cluster review, expert response, knowledge approval, chapter view, contribution records, admin dashboard. Synthetic data only.
Foundation
FR-01–05, 30; identity, access, taxonomy, configuration and security tests.
Telangana pilot
FR-06–08, 11–16, 18–25, 26, 28, 31 as authorized; candidate law/entrepreneurship scope, verified reviewers, capacity, source review and operational sign-off.
Later increments
FR-09/10, 17, 27, 29; community scale, native app if justified, broader participation and reserve reports. Activate adjacent states on readiness evidence.
Legacy traceability and decisions
FR-01–FR-18 retained from October 29 MoM/PRD v0.1; FR-08 and FR-11/12 superseded as described in §1. FR-19–31 extend the baseline. BRD §7 maps requirement groups to PRD IDs. DGR v0.3 retains DGR-001–017 and adds 018–024; those decisions remain outside this specification. No unresolved policy prevents mockups; live activation may be blocked.
Acceptance and implementation handoff
Design review: every major journey has a screen, state, role and error path. Engineering review: architecture decisions, data flows, ERD, APIs, backlog, security threat model and test plan traced to FR IDs. Pilot review: actual demand, resolution, expert capacity, quality and trust evidence; confirm financial and privacy authorization. Release owners and measurable SLA thresholds are to be assigned. This is a product baseline, not a complete low-level design or production commitment.
Evidence basis
Source identifiers S1–S8 are defined in BRD §7. Key changes derive from the 27 November meeting (AI consolidation, fellowship distinction and professional time) and user confirmations 6–10 December. NFR numerical targets, release sequencing and data entities are proposed engineering baselines, not verified system performance.
