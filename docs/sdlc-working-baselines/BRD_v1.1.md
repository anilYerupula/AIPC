# AIPC — Business Requirements Document

**BRD v1.1 | 21 December 2026 | Draft working baseline for project-team review**

All India Professionals’ Congress (AIPC) — National Digital Platform / Website Revamp

## 1. Document control and authority

| Field | Controlled position |
|---|---|
| Document ID | AIPC-BRD; revision 1.1 |
| Supersedes | BRD v1.0 (10 December 2026) for working design only; preserve v1.0 unchanged |
| Sponsor | AIPC leadership; Chairman Madhu Goud Yaskhi, as identified in project records |
| Working team | Anil Yerupula and Praneeth Ramaswamy; accountable delivery and service owners to be designated |
| Inputs | Handover v0.2 (H01–H15); BRD v1.0; PRD v1.0; DGR v0.3; IVSPR v0.1; source record in §12 |
| Downstream | PRD v1.1, DGR v0.4, leadership presentation v1.0; architecture and prototype changes require subsequent controlled review |
| Approval | Project-team review pending; institutional sign-off, funding and production authorization not granted |

**Authority and precedence.** Latest explicit stakeholder direction (S9, S10) supersedes conflicting prior design assumptions. Confirmed working direction is not an institutional resolution or authorization to collect funds, provide regulated services, or process real personal data. All unchanged v1.0 IDs are retained, including IDs formerly expressed as ranges. Additional IDs are appended within their groups. No requirement is deleted silently. The earlier PRD and DGR remain historical working baselines until their controlled revisions are produced.

Status: **C** = confirmed stakeholder working direction; **W** = proposed design requirement; **G** = institutional approval or activation gate; **H** = unvalidated research hypothesis. C/G means design direction is confirmed but real-world activation awaits approval. Priority: P0 = mandatory foundation/safety; P1 = candidate pilot; P2 = later capability. Priority and proposed owner roles in this document are recommendations, not assignments.

## 2. Executive definition and business need

AIPC publicly identifies as an Indian National Congress professional department/wing connecting professionals and entrepreneurs with policy, governance and public life. The research workstream WS01 supports this institutional self-description, not an independent legal entity determination or proof of service delivery. [S11, E09/E34/E35] The platform shall transparently disclose that affiliation and distinguish itself from government, statutory regulators and independent providers.

The proposed greenfield application is a problem-first professional knowledge and assistance platform: reliable public information, bounded initial assistance, additional approved fellowship guidance, and appropriate independent referrals where needs exceed scope. It supports voluntary professional participation separately from service records. It is not a commercial consultation marketplace, public expert-booking platform, government approval intermediary or Congress enrollment system. The institutional value proposition remains a hypothesis: reduced navigation burden, reliable next steps, continuity and accountable guidance may add value only if measured against existing alternatives.

The 29 October transcript and 24/26–27 November records describe registration friction and a service-first vision; the 30 October tester report documents seven observed issues (four high, two medium, one low, reviewer ratings). These include OTP/dashboard presentation, membership link, leadership application, empty leadership listing and navigation/search defects. The November technical discussion reported reaching a payment page after retry; this does not verify payment completion, current reliability, ownership or security. Retest authorized journeys; do not assert current defects as fact. [S1, S3, S12]

## 3. Business objectives and stakeholders

| Objective | Status | Outcome and evidence |
|---|---|---|
| BO-01 Useful public information and assistance | C | Eligible public users obtain reliable guidance or a suitable next step, without political or financial conditions. |
| BO-02 Nationally configurable platform, Telangana first | C | Demonstrated state/domain readiness before activation; no simultaneous national rollout. |
| BO-03 Distinct, inclusive AIPC fellowship | C | Verified eligibility, transparent two-year terms and separately approved benefits. |
| BO-04 Reviewed reusable knowledge | W | Safely reusable, current answers; lower repeat effort measured in pilot. |
| BO-05 Voluntary professional service, mentoring and participation | W | Opt-in contributions and documented outcomes; no automatic political linkage. |
| BO-06 Financial sustainability and authorized collections | C/G | Build provider-neutral payment interface; institutional funding and treasury controls separately approved; no forecast of viability. |
| BO-07 Trust, inclusion and accountability | C | Clear affiliation, confidentiality, safe guidance, grievances and neutral referrals. |
| BO-08 Demonstrable additionality | W/H | Compare task completion, cost, access and outcome with existing alternatives; modify or stop duplicative services. |

| Stakeholder / proposed responsibility | Business need |
|---|---|
| Public visitor / free-account user | Open knowledge, eligible initial assistance, private tracking where needed; no fellowship/donation/political consent prerequisite. |
| Prospective / active fellow | Clear eligibility, fee, schedule, term, approved additional entitlement and usage; no promise of specific expert or outcome. |
| Expert / mentor / reviewer | Separate authorization, scoped workload, confidential assignment, time limits, ability to decline or escalate, quality review. |
| Service coordinator / editorial lead | Triage, internal routing, coverage, source currency, review, corrections and escalation. |
| Independent provider / registry steward | Objective eligibility, conflict disclosure, current credentials and listing review; separate contract and payment with user. |
| Chapter / domain officers | Scoped administrative responsibility and aggregate operational reporting, not automatic case access. |
| Treasury / legal / privacy / security | Independent approval of money flows, legal scope, data purposes, safeguards and incidents. |
| Leadership / product team | Evidence of service value, capacity, risk and readiness; approved policies and traceable scope. |

No named individual is assigned a new role by this BRD. Proposed accountable roles are service owner, membership owner, editorial lead, domain authorization panel, registry steward, privacy/security lead, treasury and product owner; leadership must designate them before corresponding activation.

## 4. Scope and phased business operating model

| Included in application design/build | Excluded or deferred from initial release |
|---|---|
| Public institutional pages, searchable knowledge, domain navigation, accurate scheme/compliance orientation, status-labelled services | Guaranteed employment, grants, approvals, representation, diagnoses or outcomes; false operational claims |
| Free account, professional eligibility, distinct fellowship, configurable entitlement policy and schedules | Mandatory degree/DigiLocker, automatic Congress membership or political communications; monthly instalments |
| Private intake, safe retrieval/classification/clustering, internally assigned experts, reviewed responses, outcomes | Public expert availability, direct bookings, unbounded individualized advice, autonomous regulated advice |
| Free institutional alternative discovery; proposed qualified provider registry, neutral referral and consent workflows | AIPC consultancy fees, referral commissions, paid ranking, provider marketplace, collecting third-party fees |
| Provider-independent simulated payment interface, status/error journeys and audit; organization, CMS, privacy and aggregate metrics | Real payment collection/mandates, official receipts, settlement, banking, tax, reconciliation, refunds/disbursement execution and reserves |
| Approved events, voluntary communities, mentoring and contributions as staged capabilities | Unapproved live roles, independent chapter collections, native mobile app, mass rollout; political profiling or service-data reuse |

**Build vs launch.** Work on reversible requirements, architecture, interfaces, synthetic-data demonstrations, workflow rules, acceptance tests and engineering independently of finance. Real identity checks, paid fellowship sales, expert service and provider listings are independently gated. A public information-only release may be considered separately after content, security, accessibility and institutional authorization. It must not imply assistance is available when it is not. Existing assets/migration only after authorized inventory and assessment; greenfield direction does not establish a migration decision.

## 5. Public, fellowship and external assistance model

| Tier | Access and business rule | Boundary / disposition |
|---|---|---|
| T0 Public knowledge | Open, reviewed guides, FAQs, official sources and links, no account required | No guarantee of eligibility, official decision or resolution. |
| T1 Bounded initial public assistance | Eligible public users, including non-fellows; free initial information, orientation, triage and limited authorized human clarification where applicable | Scope, limits, capacity, exceptions and permitted domains require approval. Account only if needed for private case handling, not fellowship. Urgent needs bypass batching and ordinary queues as appropriate. |
| T2 Additional fellowship guidance | Active eligible fellow may obtain additional approved expert/professional guidance through internal assignment | Entitlements and limits configurable; not an automatic right to unlimited cases, a specific expert, priority in T1 or regulated representation. |
| T3 Independent external assistance | When needs exceed internal scope/capacity or user chooses external help, present appropriate free institutional options first; independent commercial options only when appropriate | No referral obligation; urgency, jurisdiction, eligibility and suitability can override order, with reason recorded. Contract, fees and payment directly between user and independent provider. No AIPC fee or commission. |

**Decision flow:** Problem → immediate risk/urgency screening → approved knowledge or T1 triage → resolved, needs clarification, or exceeds scope → additional approved T2 assistance if eligible and appropriate → T3 options if further assistance needed or internal help unsuitable. Public user can reach appropriate external options without joining. A fellow may choose direct external help. If no suitable provider or capacity exists, state limitation, offer safe next steps and record outcome; never manufacture a referral. Urgent matters receive suitable emergency/official pathways rather than waiting for expert batch or fellowship status. No obligation to transfer personal data or accept a referral.

**Responsibility:** AIPC is accountable for its own intake, content, qualification checks, matching, disclosure, data processing and complaints handling. The external provider is independently responsible for its contracted services, subject to applicable duties. Legal counsel must approve scope, referral disclosures, professional rules and liability language; no blanket disclaimer or legal conclusion is established here.

## 6. Business requirements — membership, professional identity and organization

The following register includes status, proposed priority, minimum business acceptance and source/gate. These criteria specify demonstrable behavior, not approved live service levels. Existing grouped BR IDs are explicitly enumerated for continuity.

| ID / status / priority | Requirement and business acceptance | Source / gate |
|---|---|---|
| BR-MEM-01, 02, 03 C/P0 | AIPC fellowship distinct from Congress membership; neither automatically creates the other; no Congress ID required for public assistance. Demonstrate independent statuses and public journey without Congress ID. | S1/S8; DGR-018 |
| BR-MEM-04 C/G P0 | ₹1,000 for two years, eligibility before payment, no duplicate active term. Demonstrate disclosed term and fee and rejection of ineligible/duplicate activation; live activation policy pending. | H01; DGR-004/005/008 |
| BR-MEM-05, 06, 07 C/P0 | Public service independent of political support, fellowship and donations; transparent INC affiliation; no political reuse of service data. Equivalent public cases receive same scope and triage irrespective of status or opt-out. | S2; H07; DGR-011 |
| BR-MEM-08 C/G P1 | Free account for private tracking, separate paid fellowship with approved additional benefits. Free user can access T1; fellow can access only approved T2; T1 queue allocation unchanged. | H07–08; DGR-004/014 |
| BR-MEM-09 W/G P2 | Reversals and statutory/approved exceptions remain possible; routine refund policy not approved. Simulated dispute must not silently erase record or assume entitlement. No live refund action. | S8; H05; DGR-016 |
| BR-MEM-10 C/G P0 | Offer quarterly, half-yearly, annual and full-term schedules only. All sum to ₹1,000; monthly plan unavailable. Annual default is a recommendation, not a settled business decision. | H02–03; DGR-004/008 |
| BR-MEM-11 C/G P0 | Optional recurring auto-debit via provider-independent interface; manual payment alternative, explicit opt-in and revocation concept. Declining mandate does not prevent schedule selection. Simulation cannot create a real mandate. | H03–04; DGR-008/016 |
| BR-MEM-12 W/G P0 | Versioned activation, grace, arrears, cancellation, expiry, renewal, mandate failure and entitlement rules. Demonstrate pending/failed/expired states without treating simulation as paid. No activation after first instalment assumed. | H02–05; DGR-004/014/016 |
| BR-PRO-01 C/G P1 | Inclusive issuer/registry, approved DigiLocker and experience-based verification; support non-degree and legacy evidence. Offer alternative route and appeal; credential verification does not confer practice authority. | S6/S8; DGR-005/015 |
| BR-PRO-02 C/P0 | Professional verification, fellowship, expert authorization, patron recognition and office roles independent. Test each status without automatic grants. | S8; DGR-019–024 |
| BR-PRO-03, 04 W/P2 | Opt-in service/mentoring and contribution recognition by documented work and human review; no political influence scoring. Withdrawal honored; recognition does not grant authority. | S2/S8; DGR-007/011 |
| BR-ORG-01 W/G P1 | Configurable geography/domain structure and scoped appointments; multiple professional affiliations, no franchise/owner model. Test overlapping roles and deny unauthorized scopes. | S1/S4/S6; DGR-001/006 |
| BR-ORG-02 C/G P1 | Donor recognition separated from roles; suitability, independent review, conflicts and recusal. Donor cannot gain authority or service preference through contribution. | S8/H12; DGR-001/002 |

### Fellowship schedule — working design

| Schedule | Instalment | Count over two years | Total |
|---|---:|---:|---:|
| Quarterly | ₹125 | 8 | ₹1,000 |
| Half-yearly | ₹250 | 4 | ₹1,000 |
| Yearly | ₹500 | 2 | ₹1,000 |
| Full-term | ₹1,000 | 1 | ₹1,000 |

No monthly option. No assumption about taxes, processing fees, effective dates, proration, partial-term activation, grace period, cancellation, arrears, renewal or auto-renewal. Those require policy and treasury review. No real checkout, bank details, official receipt or successful settlement displayed in initial build. Synthetic events clearly labeled TEST. Fees are fellowship dues in the working model, not a price for guaranteed professional consultation.

## 7. Business requirements — knowledge, service and referrals

| ID / status / priority | Requirement and minimum business acceptance | Source / gate |
|---|---|---|
| BR-KNW-01 W/P1 | Publish actionable guides with authority, source, jurisdiction, reviewer and review date; stale content flagged or removed. Official determinations distinguished from orientation. | S3/S5/S11; DGR-009 |
| BR-EXP-01–05 C/W/G P1 | Separate verification from scoped expert approval; domain competence, applicable licence, human review and limits. Unapproved/out-of-scope/expired expert cannot take regulated assignment. | S5/S8; DGR-005/019–023 |
| BR-EXP-06–10 W/G P1 | Internal availability, revocable authorization, quality supervision, no donation-based expertise; AI cannot replace regulated judgment. Test suspension, unavailable coverage, unreviewed high-risk advice denial. | S5/S8; DGR-007/009/020–024 |
| BR-EXP-11, 12 C/P0 | Internal availability and workload only; institutional intake instead of public expert selection/booking. Public and fellow views never reveal availability or unassigned case details. | H09; S8 |
| BR-EXP-13–15 C/W P1 | Safe AI-assisted classification and grouping, coordinator review, reviewed answers and approved reuse. Different jurisdiction, sensitive facts or risk require separation. Publication requires approval and redaction. | S1/S5/S8; DGR-009/011 |
| BR-EXP-16, 17 C/W P0 | Sensitive, urgent, jurisdiction-specific and individualized cases handled separately; no direct booking default. Urgent case cannot wait for batch; unsafe unsupported answer blocked. | S5/H09–10; DGR-009 |
| BR-EXP-18 W/P1 | Track response, referral, unresolved and user-confirmed resolution separately; no resolution implied by answer delivery or referral click. | S11; DGR-017 |
| BR-EXP-19 W/G P1 | Configurable fellowship case allowance, follow-up, exclusions and reset policy. No four/five-case quota approved; retrieval and reasonable clarifications not counted as new cases in design. Test configurable limits without hard-coded production value. | H08/H15; DGR-014 |
| BR-EXP-20 C/G P0 | T1 bounded free initial assistance with explicit scope and limitations, non-fellow access, appropriate urgent exception. Test equal allocation with donation and political opt-out; no forced upgrade. | H07/H10; DGR-009/017 |
| BR-EXP-21 C/G P1 | T2 additional approved guidance for eligible fellows before external referral where suitable and available. Test active/inactive entitlement, user choice and no capacity fallback. No public-tier priority. | H08; DGR-004/014 |
| BR-EXP-22 W/G P0 | Service catalogue shows planned, active, limited, paused or unavailable, geography, scope, eligibility, cost and responsible owner. Unapproved service has no misleading active CTA. | S11 G02; DGR-009/013 |
| BR-REF-01 C/G P0 | Identify suitable free statutory, government, professional-body or nonprofit alternatives first. Show eligibility and independent ownership; log reason if free option is not appropriate, unavailable or urgent pathway differs. | H10; S11 RQ09–12; DGR-009 |
| BR-REF-02 C/G P1 | External provider contract/payment separate; explain independent status, verification limits, indicative nature and user choice. Declining referral leaves eligible assistance unaffected. | H11; DGR-009/011/024 |
| BR-REF-03 C/G P0 | Objective matching by verified scope/credential where applicable, jurisdiction, service fit, language, accessibility, availability and disclosed costs; no donation, political affiliation, Kiwik commercial relationship or revenue preference. Test identical cases with changed prohibited variables; same results. | H12; DGR-002/021/024 |
| BR-REF-04 W/G P1 | Controlled provider registry: evidence source, verification date/status, expiry, scope, geography, conflicts, review and suspension. Unapproved, expired or suspended listings excluded; recheck before presentation. | H14; DGR-020/021/023/024 |
| BR-REF-05 W/G P1 | Separate opt-in before transfer of minimum necessary case details to named provider. Show recipient, purpose and fields; record consent, withdrawal where applicable and referral disposition. No sharing on link-only referral. | H11/H14; DGR-011 |
| BR-REF-06 C/P0 | No direct AIPC consultancy fees, commissions, lead fees or paid ranking in initial release. No fee collection on provider's behalf; synthetic test cannot generate payable referral or revenue. | H13; DGR-008 |
| BR-REF-07 W/G P1 | Record conflicts, complaints, correction, suspension and independent appeal; registry steward cannot self-approve conflicted listing. AIPC complaints route remains accessible even after independent referral. | H11–14; DGR-002/024 |
| BR-COM-01 W/G P2 | Moderated professional groups, events, mentoring and sessions with consent; separately approved voluntary policy input; no automatic publication of private cases. | S1/S2; DGR-007/011 |

Ranges BR-EXP-01–05, 06–10 and 13–15 preserve the prior grouped granularity, not invented individual definitions. The PRD shall retain existing FR IDs and decompose business tests into granular functional acceptance cases. Internal expert registry is separate from proposed external provider registry. Provider listings are not evidence of a partnership; user may choose a non-listed provider.

### Free alternatives and additionality

Research WS01 identified comparator leads: NALSA/TSLSA legal aid (eligibility applies), Startup India MAARG mentoring, National Career Service career services and MyGov citizen engagement. [S11 E38–E41] These are leads from the existing desk study, not verified live pathways, partnerships or blanket free eligibility. Before inclusion, validate task-level service, cost, eligibility, jurisdiction, language, accessibility, current link and ownership. Research shall compare government, statutory, professional association, nonprofit, commercial and informal alternatives. If an existing service satisfies the task better, direct the user there; do not manufacture unmet need to justify duplicative delivery.

## 8. Financial, assurance, rollout and measurement requirements

| ID / status / priority | Requirement and minimum business acceptance | Source / gate |
|---|---|---|
| BR-FIN-01 C/G P0 | No real collection initially. Future real funds only through formally designated authorized Congress accounts. H06 is stakeholder recollection, not verified bank/receipt authority. Simulated flows make no bank settlement. | H04–06; DGR-008 |
| BR-FIN-02 W/G P2 | Preserve future separate fee/contribution accounting, official receipts, donor checks, reconciliation and statutory reporting as deferred capabilities. No live issuance or legal/tax representation. | H05; DGR-008/016 |
| BR-FIN-03 W/G P2 | Reserve/contingency/operating fund concept only; no approved reserve or investment. No transfer, disbursement, interest allocation or financial execution. | H05; DGR-003/012 |
| BR-FIN-04 C/P0 | Provider-independent payment interface with synthetic success, failure, pending, cancellation, duplicate, reversal and mandate states. Demo must never trigger collection or official receipt; financial decisions do not block engineering. | H03–05; DGR-008/016 |
| BR-SEC-01 C/W/G P0 | Purpose separation, minimization, least privilege, private cases, evidence expiry/deletion, audit, complaints and incident response. Deny cross-user access and political service-data export; authorize real processing separately. | S8/H07; DGR-011 |
| BR-ROL-01 C/W/G P1 | Telangana pilot first; law and entrepreneurship candidate domains; local language, reviewer capacity, authorized scope and referral coverage required. No automatic adjacent-state activation. | S1/S12/S11; DGR-013 |
| BR-MEA-01 C/W P1 | Track demand, quality, outcomes, capacity, trust and future costs; distinguish delivered answer, referral, user-confirmed outcome and missing data. No unsupported impact or financial sustainability claims. | S1/S11; DGR-010/017 |
| BR-MEA-02 W/H P1 | Validate institutional additionality against alternatives; pilot may narrow, refer or discontinue services if no benefit or unacceptable risk. Predefine outcome measures and test comparison. | H15; S11 RQ09–12/26; DGR-010/017 |

## 9. Outcomes, evidence and validation

No primary fieldwork, validated demand, capacity baseline, current cost model or demonstrated service outcomes are established in the research baseline. The stakeholder's 50,000 professionals in one year is a recorded ambition, not an approved performance target or forecast. Other modeled population, volunteer and historical figures are excluded from business projections. Professional occupation, educational qualification, training, accounts and fellows are distinct populations. [S1/S11]

| Proposed measure | Definition / reporting rule |
|---|---|
| Public task completion | Completed eligible public tasks / observed eligible attempts; include abandonment, accessibility and language barriers; compare membership/opt-out cases. |
| User-confirmed resolution | Resolved cases / cases with outcome feedback; also show total closed cases, response count, feedback coverage and unresolved/unknown counts. |
| Referral usefulness | Users reporting suitable next step / users providing referral feedback; separately track offered, accepted, declined, no match, and confirmed service obtained, without requiring external disclosure. |
| Knowledge quality/reuse | Current approved guidance used / eligible knowledge requests; audit accuracy, stale sources, corrections and unsafe grouping independently. |
| Capacity | Queue age, assigned/accepted/declined cases, qualified available hours, response time distribution and backlog; thresholds approved after capacity trial. |
| Equity and safety | Public allocation parity under equivalent test scenarios; denied unauthorized access, high-risk routing errors, privacy incidents and complaints; severity and remediation. |
| Fellowship | Verified eligible applicants, active fellows, expired terms, entitlement use and renewal; test/synthetic counts excluded from live reporting. |
| Additionality and cost | Compare task resolution, time, cost and accessibility against alternatives; actual cost per resolved case when budget and operations established. |

All pilot metric targets, baselines, sample design and observation window require service-owner and research approval. Zero unauthorized payments, zero political-data reuse and no unapproved regulated advice are control acceptance expectations, not claims of measured performance. Proposed pilot research: consented task interviews and usability observation; compare free and independent alternatives, identify unmet needs, review expert capacity and legal/ethical scope, then measure real pilot outcomes only after authorization. WS02–WS10 remain open; preserve IVSPR-01–05 evidence/gap identifiers. Prior research estimates are not procurement quotes or legally validated findings.

## 10. Delivery gates, risks and decisions

| Gate | Required evidence / accountable approval role (proposed) |
|---|---|
| A — business working baseline | Review requirement IDs, H01–H15 coverage, assumptions and scope; project team records disposition. Enables PRD/architecture work, not public launch. |
| B — reversible build | Synthetic test data, no production endpoints or live payment keys; feature flags disabled; traceable test plan. Product/engineering/security review. |
| C — public information activation | Approved mandate/copy, source-reviewed catalogue, accessible site, security/privacy review and operating owner; leadership/content/security approval. |
| D — real public/fellow assistance | Scope, SOP, verified expert authorization, risk triage, capacity, grievance, data controls and tests; service owner/legal/domain/privacy approval (DGR-004/005/007/009/011/014/015/019–024). |
| E — external referrals | Approved criteria, verification, conflict/recusal, disclosure and consent; complaint and suspension process, current free alternatives; registry steward/legal approval. |
| F — real money activation (independent) | Approved fellowship terms, merchant and beneficiary, recurring mandate rules, settlement, receipts, reconciliation, refunds, tax/legal and staffing; authorized treasury/legal sign-off (DGR-003/008/012/016). Not a build dependency. |
| G — geographic expansion | Actual service quality/capacity, local-language/jurisdiction coverage, staffing, demand, costs and outcome evidence; leadership/service/research approval (DGR-010/013/017). |

| Risk | Mitigation / decision dependency |
|---|---|
| Misleading service availability | Catalogue status and activation control; G01/G02/G14; no fabricated outcomes. |
| Overload or unsafe guidance | Bounded intake, urgent routing, verified human review, no unapproved regulated advice; G06/G12. |
| Referral bias / conflict | Objective eligibility, conflict disclosure and recusal; reject monetary/political ranking inputs; DGR-002/024. |
| Privacy, affiliation and unwanted reuse | Transparent affiliation, separate purposes, minimized private records, access controls and no service-to-political data flow; DGR-011. |
| Unapproved paid benefits or financial activity | Synthetic only; fee schedule does not settle activation/refund/renewal rules; finance gate independent. |
| Unproven additionality and cost | WS02–10 validation, bounded pilot, comparator assessment and stop/adjust criteria; DGR-010/012/017. |
| Legacy transition and accessibility | Authorized audit and migration plan; verify critical October findings and November reported retry; test accessibility and low bandwidth. |

Open policy decisions: public assistance boundaries/urgency, fellowship allowance and entitlement start/reset/expiry, installment activation and arrears, cancellation/renewal/mandate revocation, receipt beneficiary and financial authority, professional eligibility/appeal, credential authorization and scope, provider qualification/reverification, matching governance, complaints and liability wording, data retention and consent, pilot geography/languages and capacity, budget and outcome thresholds. Existing DGR-001–024 remain open except working directions explicitly resolved; new decision IDs to be allocated in DGR v0.4, not silently closed here.

## 11. Traceability and change record

| Handover ID | BRD v1.1 disposition / requirement | Existing PRD / DGR trace or next action |
|---|---|---|
| H01 | BR-MEM-04 retained; fee/term confirmed design | FR-20/21; DGR-004/008 |
| H02 | BR-MEM-10; four schedules, no monthly | FR-20/21/28; add schedule detail; DGR-004/008/016 |
| H03 | BR-MEM-10/11; annual default W, optional mandate C | FR-28; add adapter/consent behavior |
| H04 | BR-FIN-04 simulation only | FR-28 revised; no live activation |
| H05 | BR-FIN-01–04, BR-MEM-09; live finance deferred | FR-28/29, FR-20/21 revise; DGR-003/008/012/016 |
| H06 | BR-FIN-01; recollection only | DGR-008; beneficiary verification |
| H07 | BR-MEM-05–08; BR-EXP-20 | FR-04/08/11/30; DGR-009/011/017 |
| H08 | BR-MEM-08; BR-EXP-19/21 | FR-21/22–25; DGR-004/014 |
| H09 | BR-EXP-11/12, 16/17 | FR-11/12/15; DGR-009/020 |
| H10 | BR-REF-01; BR-EXP-16/20 | FR-11/22–25 plus referral workflow; DGR-009 |
| H11 | BR-REF-02/05/07 | Add referral disclosures, consent, complaints; DGR-009/011/024 |
| H12 | BR-REF-03/04/07; BR-ORG-02 | Add neutrality and conflict tests; DGR-002/021/024 |
| H13 | BR-REF-06 | FR-28/29 scope boundary; DGR-008 |
| H14 | BR-REF-04/05/07 | New FRs after FR-31; registry activation gate |
| H15 | BO-08, BR-MEA-02, BR-EXP-22 | FR-16/31, catalogue and research; DGR-010/017 |

Retained v1.0 mapping: BO-01/BR-KNW-01 → FR-04/06/07/18; BO-02/BR-ROL-01 → FR-01/31; BO-03/BR-MEM/BR-PRO → FR-02/08/19–21; BO-04/BR-EXP → FR-11–13/22–25; BO-05/BR-COM/BR-ORG → FR-05/09/10/14/26–27; BO-06/BR-FIN → FR-28/29; BO-07/BR-SEC → FR-03/30/NFRs; BR-MEA → FR-15/16. FR-17 native app remains deferred. PRD v1.1 will refine traceability rather than renumber existing FRs.

**Revision delta:** BRD v1.0 preserved. v1.1 adds BO-08, BR-MEM-10–12, BR-EXP-20–22, BR-REF-01–07, BR-FIN-04, BR-MEA-02. BR-MEM-08/09, BR-EXP-19, BR-FIN-01–03 and scope revised; earlier five-case demonstration assumption no longer treated as operational policy. Earlier live-finance design capabilities deferred. All prior unrelated requirements carried forward at their existing maturity. No design or release approval inferred from document publication.

Change control: log change ID, requester, date, source, proposed status, rationale, affected BR/FR/DGR, risk, test impact, dependencies, decision authority and approval evidence. Retain versioned files and commit history; no overwrite of prior versions. Before PRD v1.1, review working BRD and identify any unresolved business requirement affecting interfaces; continue synthetic development for independently safe items.

## 12. Source register and evidence limitations

| Source | Locator / evidence status |
|---|---|
| S1 | AIPC planning discussion at Madhu Yaskhi house 27 Nov.docx, combined 26/27 Nov, pp.1–8: mission, membership, professional time, funding, website. Stakeholder statements, not signed policy. |
| S2 | REIMAGINING THE PROFESSIONALS DEPARTMENT.docx, §§2–10: service-first, mentoring, independent societies, voluntary participation; proposal. |
| S3 | RAW MOMs, 29 Oct transcript 00:36–09:19; MoM/PRD v0.1 §§1–5; Website Tester Report 30 Oct pp.1–3: dated observations, not current audit. |
| S4 | Presentation to Party 2 pp.2–3; Vision 2029 pp.5–8; Making AIPC partys strongest professional force pp.1–3: institutional documents and proposals, not operational evidence. |
| S5 | AIPC Ask an Expert Deep Research Report pp.1–5; AI-Powered Ask an Expert Feasibility executive summary and scope: prior secondary research, not newly revalidated. |
| S6 | Information on professions.docx §§1–5: proposed configurable taxonomy, not verified organizational roster. |
| S7 | DGR v0.2 (historical reference carried from BRD v1.0); [DGR v0.3](https://github.com/anilYerupula/AIPC/blob/main/docs/sdlc-working-baselines/DGR_v0.3.md), 24 gates. |
| S8 | 6–10 Dec prior user-confirmed directions as recorded in BRD v1.0; [BRD v1.0](https://github.com/anilYerupula/AIPC/blob/main/docs/sdlc-working-baselines/BRD_v1.0.md), [PRD v1.0](https://github.com/anilYerupula/AIPC/blob/main/docs/sdlc-working-baselines/PRD_v1.0.md). GitHub reference extracts used; earlier drafts not signed approvals. |
| S9 | [Requirements handover v0.2](https://github.com/anilYerupula/AIPC/blob/main/docs/sdlc-working-baselines/AIPC_Requirements_Handover_v0.2.md), 21 Dec, H01–15. Latest working direction. |
| S10 | User instructions 21 Dec 2026, Business Requirements and Product Development Phase: scope, fee, separation, payment deferral, sequential revisions. |
| S11 | [Institutional value research v0.1](https://github.com/anilYerupula/AIPC/tree/main/research/institutional-value/v0.1): IVSPR-01 charter, 02 RQ01–26, 03 E01–45 and claims, 04 G01–16, 05 WS01 identity and comparators. Desk findings only; WS02–10 open. |
| S12 | AIPC First Discussion - nov24.docx pp.1–7: problem-first model, Telangana pilot, candidate law/entrepreneurship, source and capacity proposals. |

**Review record:** BRD v1.1 authoring and source reconciliation complete for working review; formal approvals not recorded. This version deliberately does not assert live service capability, audited organizational counts, legal conclusions, approved financial operations, validated demand or national performance. Next controlled artifact: PRD v1.1, based on this working BRD and existing FR identifiers; DGR v0.4 then consolidates open activation decisions; leadership presentation follows the reviewed baseline.
