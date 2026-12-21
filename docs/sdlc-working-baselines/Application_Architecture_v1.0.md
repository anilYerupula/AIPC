# AIPC_Application_Architecture_v1.0.docx

> **Reference copy — extracted text, not a replacement for the original formatted document.** Source: [Google Drive working baseline](https://drive.google.com/file/d/1t1nInhba3di-zBXrZvevDNGgjTjwee56/view). Retrieved 21 December 2026. Tables, diagrams, formatting, pagination and embedded content may be altered or omitted by text extraction. The Drive document remains the authoritative editable baseline. This copy does not confer approval, production authorization or a change to current requirements.

---

PRODUCT DEFINITION  /  SOLUTION DESIGN
Application Architecture
Document
Logical architecture, module boundaries and integration design
Version 1.0  |  10 December 2026  |  Working design baseline
All India Professionals’ Congress (AIPC) — national digital platform. Prepared for project-team review; not a signed technical specification or production authorization.
1  Architecture mandate
Design one nationally extensible application with a public professional knowledge experience, private request and fellowship services, and scoped institutional operations. Start with a Telangana pilot, with law and entrepreneurship as candidate domains. The architecture must protect public service from political conditions and prevent private service or credential data from being repurposed for political profiling.
Baseline document
Architectural implication
BRD v1.0
Separate fellowship, professional verification, expert authorization and office authority; authorized treasury only.
PRD v1.0
FR-01–31 and NFR-01–09 define scope, priorities and minimum acceptance.
Information Architecture v1.0
32 PUB / ACC / OPS groups; 10 wireframe packages. Routes remain proposed.
User Journeys v1.0
UJ-01–13, state transitions, review and exception paths.
DGR v0.3
24 open governance decisions; gates for live activation, not reversible design.
Document map
2 System context and deployment approach • 3 Capability ownership • 4 Shared services and contracts • 5 Question intelligence • 6 Membership, verification and finance • 7 Data boundaries and authorization • 8 Reliability, security and operations • 9 Requirements traceability and release gates
Status convention: baseline = inherited requirement; proposal = architecture choice requiring technical review; gate = policy or operational authorization. No vendor, hosting region, provider eligibility or capacity has been verified.
ARCHITECTURE SPECIFICATION  /  02
System context and deployment approach
Logical components; connections are conceptual, not physical network specifications.
2.1  System context
Boundary
Interaction / permitted data
Public visitors / account holders
Public knowledge reads; contextual intake; authenticated access to own cases, eligibility, fellowship and receipts.
Internal operators
Scoped verification, triage, expert response, content review, organization, finance and administration workspaces.
External source publishers
Official guidance and approved source references; ingestion into editorial staging, not direct public publication.
Credential issuers / registries
Approved attribute checks or manual validation; minimal permitted evidence and consent. No provider assumed available.
Authorized payment provider / Congress treasury
Payment intent, verified settlement event, reconciliation and receipt reference; no banking credentials stored.
AI / notification providers
Redacted minimum necessary inputs; approved provider terms, access and retention controls. Notifications carry safe references, not case details.
2.2  Recommended logical topology
Layer
Component responsibilities
Experience
Responsive public site | account workspace | privileged internal workspaces.
Application edge
Session/authentication, request validation, abuse controls, API routing; authorization repeated at resource boundary.
Domain application
Public knowledge, membership, verification, case intelligence, expert knowledge, participation, organization, finance, governance.
Async processing
Durable jobs for classification, retrieval, indexing, notifications, settlement and deletion; failures isolated and retriable.
Information stores
Transactional records by domain; restricted temporary evidence; approved public search index; redacted internal retrieval index; audit and aggregate reporting.
External adapters
Credentials, payments, AI, messaging, source ingestion. Explicit consent and capability checks; sandbox first.
Proposal: begin with a modular monolith plus isolated asynchronous workers and storage boundaries. Avoid distributed-service overhead until scale, ownership or security isolation demonstrably warrants extraction. Modules expose explicit interfaces and own writes. Independently isolate temporary evidence and privileged operational access even if services share a deployment.
Trade-off: simpler deployment and transactions initially; enforce module interfaces and test isolation to avoid coupling. Physical deployment and provider selection are deferred to HLD/LLD.
ARCHITECTURE SPECIFICATION  /  03
Capability ownership and dependencies
Module identifiers ARC-M01–M10 are new architecture design identifiers, not replacements for FR IDs.
Module
Owns / responsibilities
Dependencies / boundaries
M01 Public & knowledge
Published guides, schemes, domains, public notices and search experience.
M02 approved versions; M09 coverage; no private index access.
M02 Content & knowledge publication
Source records, drafts, versioned reviewed answers, editorial approval, translation and retirement.
M05 approved response; M10 policy/audit; publish projection to M01.
M03 Identity & fellowship
Account, profile, status, entitlement, term, ID and renewal.
M04 eligibility; M08 settlement; M10 IAM. No Congress enrollment.
M04 Verification
Verification requests, attribute results, appeals, temporary evidence and deletion events.
Approved issuer adapter; M03 eligibility; M10 policy. No public certificate copies.
M05 Question intelligence
Case, triage, redaction, retrieval, cluster proposals, original case linkage, follow-up and outcome.
M02 approved retrieval; M06 assignment and review; M03 applicable entitlement.
M06 Expert knowledge
Expert scope, private availability, assignment, answer drafts, review and internal workload.
M04 verified attributes; M05 cluster/case; M02 publication candidate. No public booking.
M07 Participation
Opt-in contribution, events, mentoring, moderation and reviewed recognition.
M03 account; M09 scoped coordination; M10 consent. No donation-linked authority.
M08 Finance
Payment intents, settlement, receipts, ledger classification, reconciliation and disputes.
M03 eligibility and term; authorized treasury adapter; M10 maker/checker.
M09 Organization & coverage
Geographic/domain structures, chapter charter, scoped appointments, state/domain activation.
M10 approved role grants; M01–06 coverage policy; no auto-appointment.
M10 Governance & platform
Authorization, consent, policy versions, audit, grievance, reporting, observability and configuration.
Scoped domain events; no blanket data access or cross-purpose export.
Ownership rule
Only the owning module may create or change its authoritative record. Other modules consume scoped queries or versioned events. Reporting reads authorized projections rather than joining unrestricted operational records. UI navigation is not an authorization boundary.
ARCHITECTURE SPECIFICATION  /  04
Shared services and integration contracts
Proposed logical contracts; exact HTTP routes, schemas, events and persistence transactions belong in HLD/LLD.
Service
Contract and failure behavior
Identity / authorization
Authenticate contact; evaluate actor, role, resource ownership, purpose, jurisdiction/domain and current authorization. Default deny. Privileged MFA and session revocation.
Policy / entitlements
Resolve effective-dated policy version, eligibility and coverage; record version on consequential decisions. Unknown policy blocks gated action, not public browsing.
Workflow / jobs
Persist state and job intent; enforce legal transitions; idempotent handlers, bounded retries, dead-letter queue and operator replay. No silent loss.
Search / retrieval
Only approved current public content for public search; internal index filtered by purpose and scope. Revoke retired versions; report stale/index failures.
Notifications
Send safe status reference to verified channel; access answer after authentication. Separate optional consent; avoid duplicate sends.
Audit / telemetry
Append controlled events with actor, resource, purpose, result, correlation ID and timestamp; no raw OTP, certificate or private answer in logs.
Integration adapters
Normalize provider responses, verify authenticity, enforce timeout, consent, retry and circuit breaker. Manual fallback where approved; no default trust.
4.2  Representative interactions
Producer → consumer
Minimum contract / consistency
M04 → M03
EligibilityDecision: account ID, outcome, verified attributes/reference if permitted, policy version. No evidence image.
M08 → M03
SettlementVerified: transaction ID, amount, currency, eligibility/intent reference and effective terms. Once-only activation; mismatch to reconciliation.
M05 → M06
AssignmentRequested: cluster/case ID, redacted scope, jurisdiction, risk; check expert authorization at assignment and access.
M06 → M05 / M02
ResponseApproved: immutable answer version and scope; deliver to eligible cases. PublicationCandidate is separate; no automatic public release.
M02 → M01
KnowledgePublished/Retired: content version, jurisdiction, language, effective status; invalidate cache/index promptly.
M09 → M10 / M01
CoverageChanged / RoleGrantApproved: explicit scope and effective dates; revoke sessions/permissions as required.
Proposal: durable outbox or equivalent atomic event publication; deduplicate by event/transaction key. Reconcile stuck events and verify recovery before live launch. Synchronous decisions must not rely on stale asynchronous permission projections.
ARCHITECTURE SPECIFICATION  /  05
Question intelligence and expert knowledge
FR-11–13, 15, 18, 22–25 | UJ-01–05, 09 | PUB-02–06, ACC-06, OPS-02–06
5.1  Controlled processing pipeline
Stage / owner
Input → output and control
1 Intake / M05
Create individual case, record service limits and applicable notice, validate coverage, preserve original privately. Anonymous public-safe intake where supported; verified contact for private tracking.
2 Triage / M05
Risk, topic, language and jurisdiction; flag urgent, sensitive, low-confidence or case-specific issues for human review; never wait for batch volume on urgent matters.
3 Retrieval / M05 + M02
Search approved current versions; return applicable guidance with scope and citations. If no match, record unresolved; no generated unsupported answer.
4 Safe clustering / M05
Suggest canonical question using minimized/redacted inputs. Reject conflicting jurisdiction, material facts or risk; coordinator confirms/splits/merges with reason. Preserve links to each original.
5 Assignment / M06
Check expertise, licence where required, private availability, scope and conflicts. Expert sees assigned necessary material only. No suitable expert → honest limitation or lawful referral.
6 Response review / M06
Expert drafts sourced advice within scope. Authorized reviewer assesses accuracy, applicability, privacy and risk; return for correction or approve version.
7 Delivery / M05
Link approved version to eligible original cases; notify privately. Track delivery separately from user-confirmed resolution. Reopen or clarify where appropriate.
8 Publication / M02
Separate anonymization and editorial approval. Publish canonical answer with version, scope, sources and review date; correction/retirement triggers impact review.
5.2  AI service boundary
AI is a bounded decision-support service, not the final professional decision-maker. Treat submitted text and retrieved sources as untrusted data; prevent prompt instructions from changing policy, accessing other cases or invoking privileged actions. No uncontrolled tools, direct writes to authoritative records or autonomous publication. Maintain model, prompt-template and source-version identifiers for review.
Evaluate on expert-labeled test sets for classification, unsafe merges, source faithfulness, redaction, and escalation. Thresholds and risk taxonomy must be approved before live use. If model or retrieval fails, use human triage or reviewed guides; keep the case durable and communicate limitations.
ARCHITECTURE SPECIFICATION  /  06
Verification, fellowship and finance
FR-02, 08, 19–21, 25, 28–30 | UJ-05–08, 12–13
6.1  Independent status machines
Record
Illustrative transitions and invariants
Account / contact
Contact verified separately from professional identity. Account recovery and session changes cannot grant new professional status.
Verification
Pending → needs evidence / verified by attribute / rejected → appeal / expiry as applicable. Alternative routes; failed provider not proof of fraud.
Fellowship
Eligible → payment pending → active → expired / suspended / cancelled. ₹1,000 for two years; verified eligibility before payment; one active term.
Expert authorization
Applicant → reviewing → approved scope → paused / suspended / revoked / expired. Independent of fellowship unless approved policy says otherwise.
Payment
Initiated → pending → settled / failed → reversed / disputed as applicable. Reconciliation and adjustment history independent of fellowship state.
Entitlement
Versioned allocation, consumption, correction and expiry. Five specialized cases/year is configurable demo assumption; no debit for approved knowledge lookup or same-case clarification.
6.2  Payment and evidence control
M04 records assurance method, verified attributes, result, reference if permitted, timestamp and policy version. Evidence is temporary, tightly scoped, excluded from ordinary backups where feasible, and deleted under approved retention rules; verify provider-copy obligations. Do not collect unnecessary political or credential data. A licence check is distinct from an academic credential.
M03 requests M08 payment intent only after eligible status. Bind the intent to account, amount, currency and terms version; verified provider settlement plus reconciliation checks precede activation. Callback replay must not duplicate a term or receipt. Pending/mismatch states remain visible, with retry or dispute pathways. Reversal requires authorized review and a documented entitlement consequence.
Use parent Congress-authorized collection and ledger classifications. Reconciliation maker/checker separation applies to corrections. Patron recognition and contributions never create authority; reserve is reporting-only in the proposed later increment. No live payment, verification, expert or appointment integration until relevant DGR gates are resolved.
ARCHITECTURE SPECIFICATION  /  07
Data boundaries and authorization
Conceptual ownership, not a finalized ERD or complete permission matrix.
Information class
System of record / access constraint
Public reviewed content
M02 versions; M01 public read projection only. No private original question or unreleased draft.
Identity & fellowship
M03 account/profile/term/entitlement; own user plus narrowly authorized operations. Separate optional public profile fields.
Credential evidence
M04 encrypted temporary evidence, restricted to appointed verifier and appeal route; record minimum necessary outcome. No general search.
Case / cluster / response
M05 original case and links; M06 assigned scoped response; M02 anonymized public candidate. Original remains isolated; no cross-case exposure.
Expert profile & availability
M06 internal registry, authorization and workload; own expert and authorized coordinator/reviewer only. No public hours or ranking.
Participation & organization
M07 voluntary interests and completed activities; M09 chapter/domain and role scope. Consent for public recognition; no political inference.
Finance
M08 ledger/payment/receipt, donor eligibility and reconciliation; own receipt or authorized finance role. No payment credentials; no case text.
Audit & analytics
M10 restricted audit; aggregate projections with denominators, missingness and suppression for small groups. No individual political export.
7.2  Authorization model
Use role-based access plus resource and attribute checks: actor identity, role assignment, organization scope, professional scope, case relationship, purpose, status and effective time. Geography and jurisdiction are separate; state/domain activation does not grant access to all records in that region. Explicit appointment required; no automatic scope union across conflicting roles. Deny overrides and separation of duties for financial and review actions.
Expert can access only assigned material; coordinator only authorized queue; reviewer only required material; chapter officers view scoped activities and aggregates; finance personnel see authorized transactions; security administrators use logged, approved emergency access rather than unrestricted routine access. Recheck API, export, background jobs and search filters. On revocation, deny new requests and cancel/reassign work safely.
Upcoming artifacts: detailed role/permission matrix, conceptual ERD and retention schedule. No blanket admin privilege; no automated political influence scores or targeting based on service/credential data.
ARCHITECTURE SPECIFICATION  /  08
Non-functional architecture and operations
Inherited NFR targets remain proposals until measured and approved; no capacity or compliance certification implied.
NFR
Architectural measure / validation
01 Security
Threat model; MFA privileged roles; transport/at-rest encryption; secret rotation; dependency scanning; scoped APIs, abuse/rate controls, secure session recovery. Test object-level isolation.
02 Privacy
Purpose-separated storage, evidence deletion jobs, consent logs, access review, provider agreements and data inventory; exercise privacy/grievance requests.
03 AI safety
Expert-labeled evaluations; versioned prompts/models, human approval and emergency disable; test injection, unsafe merges and redaction. Set thresholds before release.
04 Performance
Public caching and optimized assets; paginate queues; async processing. Proposed mobile p75 LCP ≤2.5s, INP ≤200ms, CLS ≤0.1. Measure pilot workload.
05 Accessibility
WCAG 2.2 AA proposed; keyboard, screen-reader, contrast, accessible form errors and touch layouts; manual checks.
06 Reliability
Proposed 99.9% monthly availability; define SLI scope, RPO/RTO, restore drill, transaction idempotency, backpressure and degraded-mode behavior.
07 Localization
Language-ready routes and metadata; English/Telugu proposed. Human review consequential translations; jurisdiction separate from language.
08 Observability
Correlation IDs, queue age, job failures, review backlog, stale content, settlement mismatch, audit alerts; redact payloads. Incident runbooks and escalation.
09 Maintainability
Module interfaces, versioned policies/contracts, automated regression, deployment rollback, migration rehearsal; independent configuration by state/domain.
8.2  Deployment and scaling choices
Separate development, test/staging and production identities, keys, databases, provider credentials and storage. Synthetic data in design/test. Production access requires authorization and audited deployment. Scale stateless public/API instances and worker pools by measured load; prioritize urgent queues, limit throughput when reviewer capacity is exhausted, and never treat queue volume as verified service demand.
Measure public read traffic, concurrent accounts, intake rate, cluster review effort, approved-answer reuse and operational cost separately. National scale, vendor costs, numeric AI thresholds and recovery objectives remain unvalidated. Before pilot, test backup restore, failover/degradation, access revocation and provider failure.
ARCHITECTURE SPECIFICATION  /  09
Traceability, release gates and next artifacts
Coverage crosswalk of all legacy FR-01–18 and added FR-19–31. Module IDs refer to section 3.
PRD requirements
Architecture ownership
Verification focus
01–04
M10 / M03 / M01
Legacy audit, OTP, access isolation, public responsive navigation.
05–07, 18
M09 / M02 / M01
Configurable taxonomy, scoped guides, review/version and ingestion.
08, 19–21
M03 / M04 / M08
Separate statuses, eligibility before settlement, one term, entitlements.
09–10, 14, 27
M07 / M01 / M10
Moderation, safe previews, opt-in events/contributions; later features gated.
11, 22–25
M05 / M02 / M03
Safe intake, clustering, private delivery, outcome and quota accounting.
12–13, 15
M06 / M05 / M02
Expert scope, private workload, independent response/publication review.
16, 30
M10 / all owners
Aggregate metrics, consent, retention, grievances, audit and privacy.
17
M01 / M03
Responsive web first; native app deferred.
26, 31
M09 / M10
Scoped appointments, state/domain readiness and activation.
28–29
M08 / M03 / M10
Settlement/receipt/reconciliation; later reserve reports only.
9.2  Stage gates and decisions
Stage
Required exit / relevant DGR
Design / prototype
Synthetic workflows, reversible architecture, no real credentials, payments or services. Demonstrate failure paths and review controls.
Foundation
FR-01–05, 30 as applicable; security/access tests, policy and taxonomy versioning; DGR-011 privacy before processing real data.
Telangana pilot
Approved service scope, reviewer supply, coverage and operational support; DGR-004/005/008/009/013–016/018–024 where applicable; governance approvals and tested integrations.
Later expansion
Evidence of demand/outcomes and budget (DGR-010/012/017); regional readiness DGR-013; appointments/participation/finance policies DGR-001–003/006–008. No automatic activation.
9.3  Architecture decisions pending
Next: role and permission matrix; conceptual data architecture; then wireframes. HLD/LLD must resolve technology stack, physical topology, data residency, provider contracts, API/event schemas, capacity, recovery and retention. Record decisions and rationale in architecture decision records; institutional policy decisions stay in DGR v0.3. Source baseline is the five documents listed on page 1; no external vendor or legal assessment performed.
