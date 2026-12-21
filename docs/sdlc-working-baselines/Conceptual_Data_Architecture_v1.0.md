# AIPC_Conceptual_Data_Architecture_v1.0.docx

> **Reference copy — extracted text, not a replacement for the original formatted document.** Source: [Google Drive working baseline](https://drive.google.com/file/d/1z06HRukbMJeJ_SWZsnb4Dg2J4exZaQbA/view). Retrieved 21 December 2026. Tables, diagrams, formatting, pagination and embedded content may be altered or omitted by text extraction. The Drive document remains the authoritative editable baseline. This copy does not confer approval, production authorization or a change to current requirements.

---

PRODUCT DEFINITION / SOLUTION DESIGN
Conceptual Data Architecture
Entity catalog, relationships, data ownership and lifecycle controls
Version 1.0  |  10 December 2026  |  Draft working baseline for project-team review
All India Professionals’ Congress (AIPC). Inherits the BRD, PRD, Information Architecture (IA), User Journeys (UJ), Application Architecture (ARC) v1.0 and DGR v0.3. Design recommendations are not institutional approval or production authorization.
1  Data design mandate
The following is a conceptual model, not a physical schema. Entity IDs are proposed; preserve authoritative module ownership (ARC M01–M10). Each record carries a stable opaque ID; consequential decisions reference versioned policy and scope. Data minimization, independent lifecycles and purpose-separated access are inherited constraints.
Data family
Authority / access boundary
Identity and fellowship
M03: account/contact/profile/term/usage; own or explicitly authorized access.
Verification
M04: attribute outcomes; evidence reference only if permitted; temporary encrypted evidence outside normal search.
Private assistance
M05: original case, cluster links, case state and outcomes. Private originals never published.
Expert and knowledge
M06: expert scope, assignments, reviewed answer; M02: publication and source versions; M01 public read projection.
Participation and organization
M07 contribution/event records; M09 geography, domains, units and approved appointments.
Finance and governance
M08 transactions/receipts/ledger; M10 permissions, consent, privacy, audit and policy.
Key relationship notation
1 : N = one-to-many; 0..1 = optional single association; N : M = many-to-many through a link entity. Relationships do not confer access. Actual keys, indexes, constraints, retention durations and migration are HLD/LLD decisions.
2  Identity, verification and fellowship
FR-02/05/08/19–21/25/30 | UJ-05–08/13 | M03/M04
Entity / owner
Minimum conceptual attributes
Relationship / invariant
E01 Account / M03
account ID, contact status, account state, locale
1:N E02/E05; 0..1 E03 profile; one identity across roles.
E02 Contact / M03
channel, protected value, verified at, status
1:N per account; contact ≠ professional identity.
E03 ProfessionalProfile / M03
experience, declared role, preferences, visibility
0..1 per account; N:M E20 via profile affiliation.
E04 VerificationCheck / M04
attribute, method, outcome, permitted reference, dates, policy version
N:1 account; separate credential, experience and licence.
E05 EligibilityDecision / M04
decision, reviewer, reason, evidence/check links, version
N:1 account; approved effective decision before payment.
E06 FellowshipTerm / M03
member ID, start/end, state, eligibility/settlement links
N:1 account; at most one active term. ₹1,000 / two years.
E07 EntitlementPolicy / M03
version, benefit, allowance, window, exceptions
1:N terms; five cases/year demo only.
E08 EntitlementUsage / M03
case reference, debit/reversal, effective window, idempotency key
N:1 term, N:1 case; no charge for reuse/clarification.
E09 EvidenceEnvelope / M04
temporary token, access scope, expiry, deletion status
0:N per check; no permanent copy or public lookup.
Expiry of a term ends paid entitlements, not free account or independent professional/expert status by default. Appeal creates linked review history rather than overwriting an earlier decision. Failed provider response is not evidence of fraud.
3  Question intelligence and knowledge
FR-06/07/11–13/15/18/22–25 | UJ-01–05/09 | M02/M05/M06
Entity / owner
Minimum conceptual attributes
Relationship / invariant
E10 Case / M05
case ID, requester optional, protected original, domain, jurisdiction, language, risk, state
N:0..1 account; private. Separate from outcome.
E11 Cluster / M05
canonical question, redacted context, scope, risk, review status
1:N links; not a public article.
E12 ClusterMembership / M05
case/cluster IDs, decision, reason, valid from/to
N:M history; one active routine cluster per case proposed.
E13 ExpertAuthorization / M06
account, allowed scope, licence status, approval, expiry
N:1 account; effective authorization separate from fellowship.
E14 Availability / M06
expert, time window, capacity, pause
N:1 authorization; internal only.
E15 Assignment / M06
case OR cluster, expert scope, state, timestamps
N:1 expert authorization; check on every access.
E16 ReviewedAnswer / M06
answer ID/version, assignment, source links, review and scope
1:N versions per answer; only approved version delivered.
E17 CaseDeliveryOutcome / M05
case ID, answer version, delivery, outcome, follow-up
N:1 case; distinct delivered/resolved.
E18 KnowledgeVersion / M02
canonical article ID/version, scope, language, sources, approval, review due
N:1 article; optional derived answer; independent publication gate.
E19 SourceRecord / M02
URI, authority, version/date, jurisdiction, review status
N:M linked to answer or knowledge version.
AI metadata: classification and cluster proposal retain model/template version, evidence references and confidence/risk review state; no unapproved automated answer or authoritative write. Store minimized inputs; original case never enters public index.
4  Organization, contribution and finance
FR-05/09/10/14/16/26–31 | UJ-10–13 | M07–M10
Entity / owner
Minimum attributes
Relationship / invariant
E20 Domain / M09
taxonomy ID, parent, label, status
Tree of domain/specialization/role; multiple affiliations.
E21 Geography / M09
type, official reference, parent, effective dates
Administrative geography distinct from jurisdiction/org unit.
E22 OrgUnit / M09
type, parent, geography mapping, charter state
Separate chapter and domain relationships.
E23 RoleAssignment / M10
account, role, explicit domain/org scope, purpose, start/end, approval
N:1 account; grant history and revocation.
E24 Coverage / M09
state/domain, jurisdiction, language, readiness and state
N:M state/domain; no automatic grant.
E25 ContributionRecord / M07
opt-in task, consent, completion, review
N:1 account; recognition decision separate, no political score.
E26 Event / participation / M07
event, organizer, public status, enrollment/consent
N:M account through registration.
E27 Transaction / M08
intent, account, amount/currency, provider ref, state
Unique settlement reference; intent linked to eligibility when relevant.
E28 Receipt / M08
transaction, receipt number, issue/reversal history
One current receipt per settled transaction; history retained.
E29 LedgerEntry / M08
transaction, authorized category, amount, reconciliation state
N:1 transaction; maker/checker correction record.
E30 PolicyConsent / M10
policy version, account, purpose, decision/time
Versioned notices, optional consent and withdrawal.
E31 PrivacyRequest / M10
request, assigned owner, state, disposition
Own status; scoped processing.
E32 AuditEvent / M10
actor, action, resource ref, purpose, result, time, correlation
Append only; no OTP/evidence/private payload.
5  Relationship map and invariants
Relationship path
Cardinality / constraint
Account → Profile → domain affiliation → Domain
1:0..1 profile; N:M domain via affiliation (declared vs verified separate).
Account → VerificationCheck → EligibilityDecision
1:N checks and decisions; decisions reference applicable checks, no direct evidence copy.
EligibilityDecision → Transaction → FellowshipTerm
1:N attempts; one successful activation per settlement; term bound to eligibility and policy.
Case → ClusterMembership → Cluster → Assignment → ReviewedAnswer
N:M case/cluster history; assignment targets case XOR cluster; response approval version immutable.
ReviewedAnswer → CaseDeliveryOutcome; ReviewedAnswer → KnowledgeVersion
1:N private deliveries; 0:N independently cleared publication versions.
Account → ExpertAuthorization → Assignment
1:N scoped authorizations; assignment does not extend scope.
Account → RoleAssignment → OrgUnit / Domain
N:M via dated scoped grants; no political or payment-derived rights.
Transaction → Receipt / LedgerEntry
1:N historical receipts/entries; adjustment independent approval.
Lifecycle and retention design
Public versions retain provenance and retirement history. Case originals, professional profile, financial and audit data use separate access and approved retention schedules. Credential evidence deleted after approved processing/appeal retention; record deletion event, including provider copies subject to obligations. No production duration is assumed. Deletion and legal-hold exceptions are scoped and audited.
Data acceptance gates
Test uniqueness of activation and receipt, cross-case isolation, forbidden public indexing, expiry/revocation, incompatible cluster rejection, independent delivery/outcome, consent withdrawal and evidence purge. Reconcile payment and ledger records; record source version on published guidance. DGR-005/008/011/014–016/020–024 remain open. ERD physical schemas, data dictionary, indexes, backup policy and migration plan follow in technical design.
