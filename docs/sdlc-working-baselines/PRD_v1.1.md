# Product requirements

AIPC-PRD v1.1. All India Professionals’ Congress website revamp. Working draft for project review, 22 December 2026.

## 1. Product decision and release scope

**Build a website where a person can find a reliable next step without joining or paying.** Someone who needs confidential help can use a free account. An eligible fellow may receive additional guidance under approved terms. People may decline external help without losing access to public assistance.

This revision supersedes PRD v1.0 for working design. It implements BRD v1.1 and handover v0.2, retains FR-01 through FR-31 and NFR-01 through NFR-09, and adds FR-32 through FR-44. The team has yet to approve the baseline. No deployment, procurement, processing of real records or financial activity follows from publication.

### Delivery boundaries

| Stage | Product scope | Exit evidence |
|---|---|---|
| A. Baseline | Resolve conflicting assumptions in favour of H01–H15. Preserve earlier files and homepage v1.6. | Project team records scope disposition, owners and open decisions. |
| B. Build | Use fictional people, cases and providers, simulated identity checks and isolated test payments. | Engineering and security demonstrate disabled live adapters, denial tests and rollback. |
| C. Information | Independently releasable affiliation, approved guides, availability and help pages. | Content owner and leadership verify claims. Accessibility, privacy and security reviews pass. |
| D. Assistance | Authorize a specific service, state, language and tier. Open public help independently of paid benefits. | Service owner demonstrates staffing, triage, current expertise, supervision and complaints handling. |
| E. Referrals | Review an external registry and data transfer separately. Reviewed public links can stand alone. | Independent listing checks, conflicts, alternatives, consent and appeal tests. |
| F. Money | Defer all real financial implementation. | Treasury and legal approval plus separately commissioned, tested integration. |
| G. Expansion | Consider a further state or service only on evidence. | Pilot outcomes, cost, trust, local capacity and language coverage reviewed. |

**How to read this document.** Sections 2–8 specify functional behaviour. Sections 9–13 define state, interface and access rules. Sections 14–17 cover quality, evidence, test scenarios and controlled changes. Gate letters match BRD §10. Gates D, E and F have independent decisions.

## 2. Discovery, access and identity

The register uses **C** for stakeholder direction, **W** for proposed product behaviour and **G** for a pending activation decision. A combination retains both qualifications. P0 covers foundations and safety, P1 a candidate pilot and P2 later work. All acceptance tests are specifications. None records a passed implementation test.

| Requirement | Required behaviour and BRD trace | Minimum acceptance and dependency |
|---|---|---|
| FR-01<br>P0 W/G | Inventory current pages, domains, assets, data owners and rights. Record keep, replace, redirect or retire decisions. **BR-ROL-01, BR-SEC-01** | **AC-01** Record ISS-01 to ISS-07 and the November retry separately. Without authorization, mark untested. Migrate nothing by default. DGR-011/031. |
| FR-02<br>P0 W | Provide contact verification by one-time code, with resend, expiry, rate limits, recovery and return to the intended screen. **BR-MEM-08, BR-SEC-01** | **AC-02** Reject expired and replayed codes. A valid retry redirects once and grants contact verification only. Explain recovery accessibly. DGR-011. |
| FR-03<br>P0 W/G | Enforce server-side scope, privileged authentication, audit, backup and recovery. **BR-SEC-01** | **AC-03** A revoked operator cannot open a cached case or retry an export. Restore an isolated backup and replay revocations. DGR-011/031. |
| FR-04<br>P0 C/W | Display INC affiliation, independent status from government, navigation and service limits on responsive web pages. **BR-MEM-05–07, BR-KNW-01** | **AC-04** On mobile and keyboard, reach a public guide, limits and complaint route without sign-in, fellowship, donation or political consent. DGR-026/031. |
| FR-05<br>P1 W | Manage domain, specialization and role separately from geography, work arrangement and qualification. **BR-PRO-01, BR-ORG-01** | **AC-05** A reviewer adds a category without deployment. A non-degree applicant chooses multiple domains without receiving office or service privileges. DGR-006/015. |
| FR-08<br>P1 C/G | Offer a private free account with independent profile visibility and communication choices. **BR-MEM-01–03, BR-MEM-05–08** | **AC-08** A user who declines optional contact retains their own cases. Neither Congress enrollment nor fellowship is created or required. DGR-011/018. |
| FR-17<br>P2 W | Defer the native mobile application. Keep critical routes usable in a browser. **BR-ROL-01, BR-SEC-01** | **AC-17** Complete discovery, sign-in, private tracking and error recovery on mobile without an app install. DGR-031. |

**Journey links.** UJ-01, UJ-06 and UJ-13 use PUB-01, ACC-01 to ACC-03 and ACC-10. M01 presents public pages. M03 owns account state. M10 enforces access.

## 3. Knowledge and service availability

A visitor should be able to identify who operates a service, what is available today and what to do when a guide is insufficient. A published guide alone cannot enable intake.

| Requirement | Required behaviour and BRD trace | Minimum acceptance and dependency |
|---|---|---|
| FR-06<br>P1 W | Search guides by problem, domain, jurisdiction and language. Show prerequisites, steps, official sources, reviewer and review date. **BR-KNW-01** | **AC-06** Retire an expired guide from current results and caches. A visitor can still find a reviewed alternative or explicit gap. DGR-009/026. |
| FR-07<br>P1 W | Separate drafting, approval, release, correction and retirement. Preserve revisions and recheck sources. **BR-KNW-01, BR-SEC-01** | **AC-07** Self-publication fails. An independent approver can release a version, retrieve its predecessor and withdraw a broken link. DGR-026/031. |
| FR-18<br>P1 W | Capture origin, retrieval date, permitted use and source version for imported or AI-assisted drafts. **BR-KNW-01, BR-EXP-13–15** | **AC-18** An unreviewed import cannot appear in public results or feed an answer. A source change creates a review task. DGR-009/026. |
| FR-31<br>P1 C/W/G | Activate by state, domain, language and service under versioned coverage rules. Telangana is first for consideration. **BR-ROL-01, BR-EXP-22** | **AC-31** Missing evidence or second approval blocks activation. Approving one combination leaves neighbouring states and other languages off. DGR-013/031. |
| FR-32<br>P0 W/G | Show planned, active, limited, paused or unavailable status with geography, owner, scope, eligibility, charges, exceptions, review date and help route. **BR-EXP-22** | **AC-32** A paused service refuses new requests even through a saved link. Limited service lists its restrictions and checks them again on submit. DGR-009/013/026. |
| FR-44<br>P0 W/G | Bind each public claim to evidence, date, owner, approved wording, scope and expiry. Distinguish intent from verified delivery. **BR-KNW-01, BR-MEA-01, BR-EXP-22** | **AC-44** Reject an unsourced impact figure, promised response time or unsupported partnership. Remove expired claims from search and translations. DGR-017/026. |

### Coverage rule

M09 stores the coverage decision. M01 displays only the current published view. M02 owns approved copy. If the decision is missing, expired or contradictory, suppress the action and show an honest limitation. Keep existing case access and complaints available under their respective controls.

## 4. Public intake and the expert desk

**First screen for urgency.** Public orientation can proceed without an account. Request authenticated contact only when the user needs a private reply or tracking. Do not solicit a political preference or require professional status.

| Requirement | Required behaviour and BRD trace | Minimum acceptance and dependency |
|---|---|---|
| FR-11<br>P1 C/W | Start from a guide or problem. Capture minimum context and explain private handling before submission. **BR-EXP-11–12, BR-EXP-16–17, BR-EXP-20** | **AC-11** An anonymous visitor sees safe guidance. A free user can submit privately. Search, URLs and notices reveal no case text. DGR-009/011. |
| FR-33<br>P0 C/G | Apply bounded T1 help equally. Show scope, limits, urgency route and options if capacity runs out. **BR-MEM-05–08, BR-EXP-20** | **AC-33** Paired cases with the same need receive identical scope and queue treatment despite different membership or opt-out settings. No paid bypass. DGR-009/017. |
| FR-22<br>P1 C/W | Classify language, risk, topic, jurisdiction and intent. Redact identifiers and retrieve current approved sources. **BR-EXP-13–17** | **AC-22** Missing sources, uncertain jurisdiction or low confidence trigger human review or a safe limitation. Urgency interrupts the queue. DGR-009/011/021. |
| FR-23<br>P1 W | Propose equivalent questions for scoped coordinator review. Maintain original private links and split or merge history. **BR-EXP-13–17** | **AC-23** Block incompatible facts, jurisdiction, sensitivity or risk. Require a reason to split or confirm a safe group. No cross-user visibility. DGR-009/011. |
| FR-12<br>P1 C/G | Assign internally by current scope, authority, capacity and availability. Allow decline, pause and checked delegation. **BR-EXP-01–12, BR-EXP-17** | **AC-12** Recheck every reassignment. Expired or unavailable experts cannot accept. Public APIs disclose no roster, hours or booking route. DGR-019–024. |
| FR-13<br>P1 W/G | Require professional review of accuracy, safety and fit before delivery. Seek separate editorial and privacy approval for reuse. **BR-EXP-06–10, BR-EXP-13–16** | **AC-13** Block self-approval and unreviewed personal advice. Withdraw a faulty version, retain history and flag affected deliveries for correction. DGR-009/020/024. |

**Operational trace.** UJ-02 to UJ-04 use PUB-04, ACC-06 and OPS-02 to OPS-06. M05 retains cases. M06 owns assignments. M02 accepts only independently approved, anonymized knowledge.

## 5. Eligibility, terms and case usage

Professional verification, AIPC fellowship, Congress membership, authorization to advise, office and patron recognition each have separate state. Never derive one from another. AIPC does not enroll users in Congress through these flows.

| Requirement | Required behaviour and BRD trace | Minimum acceptance and dependency |
|---|---|---|
| FR-19<br>P1 C/W/G | Support approved issuer or registry checks, optional DigiLocker, legacy credentials and manual experience review. Allow appeal. **BR-PRO-01–02, BR-SEC-01** | **AC-19** Provider failure offers a fallback. A different reviewer handles appeals. Log evidence deletion and retain only approved attributes. DGR-005/011/015. |
| FR-20<br>P1 C/G | Require eligibility before a test intent. Model one two-year term at ₹1,000, with effective dates governed by policy. **BR-MEM-04, BR-MEM-12, BR-FIN-04** | **AC-20** Reject ineligible or duplicate active applications. Neither test success nor first instalment starts a real term. DGR-004/008/025. |
| FR-21<br>P1 C/W/G | Version benefits, expiry, renewal, certificate preview and dispute status. Keep official receipts disabled. **BR-MEM-08–09, BR-MEM-12, BR-EXP-19** | **AC-21** Expiry stops new paid benefits while retaining free help and dispute history. Never issue a valid certificate or assume renewal. DGR-004/014/016/022. |
| FR-24<br>P1 W | Deliver an approved version privately to each eligible recipient. Track status, outcome, correction and reopening separately. **BR-EXP-18, BR-MEA-01** | **AC-24** Two recipients see only their own records. A delivered answer remains outcome unknown until feedback. An unresolved case can reopen. DGR-011/017. |
| FR-25<br>P1 W/G | Apply a versioned case rule and handle urgency, exceptions and reversal of erroneous usage. **BR-EXP-16, BR-EXP-19–21** | **AC-25** Search, T1, clarification and repeated events consume no new allowance. Urgent routing works even at a configured limit. DGR-009/014. |
| FR-34<br>P1 C/G | Offer approved T2 guidance before an external route when eligible, suitable and available. Permit direct external choice. **BR-MEM-08, BR-EXP-21** | **AC-34** A synthetic active fellow can accept or decline an approved offer. With absent policy, expired term or no capacity, preserve T1 and show suitable alternatives. DGR-004/014/025. |

**Usage dependency.** UJ-05, UJ-07 and UJ-08 connect M03, M04 and M05. No production allowance, reset period, start date or treatment of in-flight cases has been approved. Section 10 defines the proposed test policy.

## 6. Independent referrals and complaints

AIPC retains responsibility for its own screening, matching, disclosures, data handling and complaints. The independent provider contracts with and charges the user directly. Counsel must review the wording and scope before use.

| Requirement | Required behaviour and BRD trace | Minimum acceptance and dependency |
|---|---|---|
| FR-35<br>P0 C/G | Identify suitable free official, statutory, professional-body or nonprofit routes first. Explain eligibility and ownership. **BR-REF-01, BR-EXP-16** | **AC-35** Show a suitable free route before a paid option. Record why no free route fits or why urgency changes the order. Never delay urgent help. DGR-009/028. |
| FR-36<br>P1 W/G | Keep a distinct provider registry with evidence source, scope, geography, credentials, verification date, expiry, status and conflicts. **BR-REF-04** | **AC-36** Exclude draft, expired, suspended and unverified entries at search, display and handoff. Expert status never creates a listing. DGR-021/023/027. |
| FR-37<br>P0 C/W/G | Filter by scope, required credentials, jurisdiction, fit, language, accessibility, availability and disclosed cost. **BR-REF-03, BR-ORG-02** | **AC-37** Change only synthetic donor, political or Kiwik revenue markers outside the matcher. Candidate set and order must stay identical. Log policy version. DGR-002/028. |
| FR-38<br>P1 C/G | Explain independence, verification limits, conflicts, fees and absence of guarantees. Allow refusal and unlisted choice. **BR-REF-02, BR-REF-06** | **AC-38** Declining preserves eligible help. No commission, payable lead, provider checkout, AIPC consultancy charge or paid placement is generated. DGR-008/029. |
| FR-39<br>P1 W/G | Separate link-only navigation from explicit permission to transfer named fields for one purpose to one recipient. **BR-REF-05, BR-SEC-01** | **AC-39** No case data on click. Withdrawal before dispatch cancels transfer. Changed recipient, purpose or fields requires new consent. DGR-011/029. |
| FR-40<br>P1 W/G | Accept listing complaints and corrections after referral, with independent investigation, temporary suspension and appeal. **BR-REF-07, BR-ORG-02** | **AC-40** A conflicted steward cannot decide. A suspended entry disappears from pending offers. Appeal is assigned separately with reasons and notice. DGR-002/024/027/029. |

**Proposal.** Extend UJ-02, UJ-05 and UJ-13. Test link-only alternatives first. Keep both the directory and transfer functions disabled until their respective approvals exist.

## 7. Payment simulation and deferred operations

The build must run with no live payment credentials, beneficiary, bank details or production endpoints. Display **TEST — no money moved** on each transaction screen and generated event view. Never solicit real payment details. Keep payment simulation out of the public release.

| Requirement | Required behaviour and BRD trace | Minimum acceptance and dependency |
|---|---|---|
| FR-28<br>P0 C/G | Replace the live gateway scope with a provider-independent test interface for intents, status, callbacks and disputes. **BR-FIN-01, BR-FIN-04, BR-MEM-09, BR-REF-06** | **AC-28** Replay success, failure, cancellation and reversal events. No bank call, official receipt, refund, entitlement, donation or provider fee results. DGR-008/016. |
| FR-29<br>P2 W/G | Defer accounting, receipts, contribution classification, reconciliation, budget and reserve execution. Retain interface boundaries only. **BR-FIN-02–03** | **AC-29** No enabled ledger posting, reserve transfer, disbursement, investment or settlement export. Future tests require separate authority and maker/checker review. DGR-003/008/012. |
| FR-41<br>P0 C/W/G | Offer exactly the schedules below. Server and client must use the same versioned plan and full-term cost. **BR-MEM-04, BR-MEM-10, BR-MEM-12** | **AC-41** Reject monthly, wrong total, stale plan version and wrong instalment count. A user can change a proposed annual selection before confirmation. DGR-004/025. |
| FR-42<br>P0 C/W/G | Offer explicit, optional simulated recurring debit for instalments. Manual payment remains available. **BR-MEM-11–12, BR-FIN-04** | **AC-42** The mandate starts off. Decline, revoke or fail it without losing manual choice. A full-term one-off payment cannot trigger renewal. DGR-016/025/032. |

### Two-year fellowship dues in the test interface

| Schedule | Instalment | Count | Total |
|---|---|---|---|
| Quarterly | ₹125 | 8 | ₹1,000 |
| Half-yearly | ₹250 | 4 | ₹1,000 |
| Annual | ₹500 | 2 | ₹1,000 |
| Full term | ₹1,000 | 1 | ₹1,000 |

Annual preselection is a recommendation only. It never constitutes a debit instruction. Dates, grace, charges, taxes, cancellation, reinstatement, refunds and renewal remain open. H06 supplies no authority to name a payee.

## 8. Participation, operations and reporting

Keep voluntary professional contribution separate from private assistance. Provide a distinct invitation and withdrawal route. The system must never derive a political profile from case history, occupation, contribution or service usage.

| Requirement | Required behaviour and BRD trace | Minimum acceptance and dependency |
|---|---|---|
| FR-09<br>P2 W/G | Moderate professional groups with audience rules, reporting and escalation. **BR-COM-01** | **AC-09** Remove a participant and verify that private content is inaccessible. A moderator can resolve or escalate a report. DGR-007/011. |
| FR-10<br>P2 W | Publish only explicitly approved public previews. **BR-COM-01, BR-SEC-01** | **AC-10** Private titles, replies and case data remain absent from previews, search, metadata and caches. DGR-011/026. |
| FR-14<br>P1 W/G | Offer approved events and learning sessions with separate attendance and notification choices. **BR-COM-01** | **AC-14** An attendee can decline optional messages and retain event access without political support. DGR-007/011. |
| FR-15<br>P1 W | Give authorized coordinators workload, age, backlog, decline and capacity views. **BR-EXP-06–12, BR-MEA-01** | **AC-15** A coordinator sees only assigned scope. A patron sees no expert performance, hours or pending cases. DGR-007/009. |
| FR-16<br>P1 W | Separate verified professionals, fellows, answered cases and outcomes. Record missing feedback. **BR-MEA-01, BR-EXP-18** | **AC-16** Exclude simulations from live reports. Reconcile eligible totals and unknowns. Block individual campaign exports. DGR-011/017. |
| FR-26<br>P1 W/G | Configure chapter charters, geographic and domain roles, limits and conflict review. **BR-ORG-01–02** | **AC-26** Reject a donated role, self-appointment and a cross-scope grant. Enforce expiry and recusal. DGR-001/002/006. |
| FR-27<br>P2 W/G | Enable opt-in mentoring, service records, separately consented policy input and reviewed recognition. **BR-PRO-03–04, BR-COM-01** | **AC-27** Withdrawal ends future matching. Recognition creates no access rights. A case cannot become policy input by default. DGR-007/011. |
| FR-30<br>P0 C/W/G | Apply purpose, minimum collection, retention, deletion, grievance, audit and incident rules. **BR-SEC-01, BR-MEM-05–07** | **AC-30** Deny another user’s record and political export. Show evidence expiry, grievance receipt and incident escalation. DGR-011/024. |
| FR-43<br>P1 W/G | Compare eligible tasks with existing alternatives using an approved protocol. **BR-MEA-02** | **AC-43** A report distinguishes no evidence, no improvement and improvement, with comparator, denominator and limits. DGR-010/017/030. |

## 9. Case handling and expert authorization

### Service state transitions

| Event | Rule and responsible actor | Result or exception |
|---|---|---|
| Entry and urgency | M05 checks service coverage and signals of urgency before normal routing. Never wait for sign-in, batching or payment to show urgent routes. | Direct to approved official or emergency information where suitable. If uncertain, stop automated advice and request priority human review where available. |
| Received to triaged | R08 confirms language, jurisdiction, safety, tier and minimum facts. A missing detail creates a private clarification request. | If there is no safe route, explain the limitation and record no capacity or outside scope. Do not fabricate an expert. |
| Knowledge match | Compare current source, version and scope. Low-risk reviewed general guidance can be returned with references. | Missing, stale or inconsistent evidence blocks automatic reuse. Keep sensitive and personal matters private. |
| Group review | Suggest a redacted group only for equivalent low-risk cases. R08 confirms every member and records the reason. | A jurisdiction or material fact change forces separation. Keep the original IDs and delivery audiences isolated. |
| Assignment | M06 checks expert scope, licence if required, geography, availability, conflicts and active authorization. | Decline or timeout returns work to R08. Reassign only after fresh checks. Offer alternatives on exhaustion. |
| Draft to delivery | R05 drafts with source and scope. A distinct authorized R10 approves the response. M05 delivers privately. | Return rejected work with a reason. Recheck authorization at delivery. Pause affected work after revocation or correction. |
| Feedback and closure | Record delivered, referred, declined, unresolved or closed events separately from user feedback. | Only explicit user feedback sets resolution. Missing feedback remains unknown. Reopen with linked history. |
| Optional reuse | R11 reviews a separate redacted derivative for provenance, scope and publication rights. | Publication requires separate approval. Retire recalled content and notify affected recipients through a private route. |

### Authorization lifecycle

**Apply or invite → verify attributes → independent panel review → authorize defined scope → recheck → renew, pause, suspend, expire or revoke.** No fellowship, donation or office automatically grants expertise. A non-fellow invitation and effects of fellowship expiry remain separate decisions under DGR-019 and DGR-022.

Recheck at read, assignment, delegation and delivery. A restriction cancels pending access immediately and returns unfinished work to the coordinator. Hold affected answers for independent review. Do not expose queues to the public.

## 10. Fellowship and test transactions

### Independent states

| Record | Transition rule | Failure or open policy |
|---|---|---|
| Verification | Pending, more evidence, verified attributes or rejected. An appeal returns to a different reviewer. | Failed integration is inconclusive. Show alternate evidence and a remedy. No permanent certificate archive. |
| Fellowship | Model eligible, pending, active, suspended, expired and cancelled states in separate fixtures. | Simulated success never changes the real status. Trigger, arrears, grace, reinstatement, proration and renewal await policy. |
| Entitlement | Evaluate term, approved benefit, domain, version, capacity and remaining allowance on each request. | Missing policy blocks T2 only. Preserve T1, urgent information and appropriate free options. Route disputed or in-flight rights to review. |
| Usage | Proposed fixture reserves one eligible new T2 case atomically, commits on approved delivery and releases on cancellation or no service. | Enforce uniqueness by term, case and policy version. Exclude clarifications. Record corrections as linked adjustments. No production quota. |

### Provider-independent test contract

M03 supplies a synthetic eligible reference and plan version. M08 exposes create intent, inspect status, request or revoke simulated mandate and ingest test event. A request contains a TEST environment, opaque intent and event IDs, idempotency key, instalment index, integer paise, INR and policy version. Reject unknown bindings, currency, amount, index, mode or transition.

| Event | Permitted effect | Observable control |
|---|---|---|
| Initiate or pending | Create one TEST intent or return its last known state. | A retry with the same key returns the same intent. A conflicting payload fails. |
| Success or failure | Pending can end in simulated success, failure or cancellation. Timeout remains unknown pending review. | Success shows no settlement. Retry a failed attempt with a new linked ID. Block concurrent duplicates. |
| Late or repeated | Duplicate events are no-ops. Quarantine incompatible, stale or out-of-order events. | A late success after cancellation cannot silently reactivate an intent. Capture reason without sensitive data. |
| Reversal or dispute | Append dispute or reversal to test history, retaining the original event. | No payout, receipt, deletion, tax statement or automatic benefits decision. Separate reviewer resolves a test dispute. |
| Mandate | Off, requested, simulated active, failed, revoked or expired. Require explicit opt-in for each new instruction. | Revoke before next attempt and suppress it. Never reactivate through replay or treat revocation as cancelling membership. |

## 11. Referral and redress workflow

### Selection and transfer

| Stage | Decision and minimum record | Negative path |
|---|---|---|
| Determine need | Record out-of-scope need, lack of capacity or user choice. Offer suitable additional fellowship support if applicable. | Do not force an upgrade, wait for a quota or postpone urgent action. |
| Check free options | Verify task, cost, ownership, eligibility, geography, language, access, current link and date. Explain restrictions. | If no appropriate route exists, record the reason. A provider list cannot suppress a suitable free route. |
| Select candidates | Filter current, approved, in-scope entries. Use stated access needs, language, availability and disclosed cost. | Missing required evidence fails closed. No match gives an honest limitation and independent options, never a fabricated recommendation. |
| Resolve conflicts | Exclude unresolved conflicts and conflicted reviewers. Disclose managed interests. Proposed tie rule uses stable neutral listing IDs, with exposure review. | Donor, politics, referral income, Kiwik commercial status and paid promotion cannot enter filters, score or tie-breaks. |
| Present an offer | Identify provider, independent contract and payment, scope, verification limits, fees, conflicts, complaints and no guarantee. | Allow decline or a different provider. No penalty. No fee, commission, sale of leads or third-party collection by AIPC. |
| Link or transfer | Default to a clean external link. Optional sharing names one recipient, purpose, field list, notice version and affirmative choice. | Suppress case identifiers, referrer data and tracking parameters. Check consent and listing again at dispatch. Fail closed on withdrawal. |
| Record outcome | Separate offered, accepted, refused, no match, transferred, service obtained and reported resolution. | On withdrawal after dispatch stop further sharing, record the request, explain limits and route remediation. Never promise retrieval. |

### Complaint lifecycle

**Receive → acknowledge → assess immediate harm → restrict if necessary → investigate independently → decide and notify → permit appeal → close or reopen.** Provide an accessible route even without an active term or referral acceptance. Record a complaint ID, limited evidence, affected listing or answer version, conflict check, assigned reviewer, actions and reasons.

A suspended listing must disappear from existing and new offers. Notify affected users when appropriate. Reinstatement requires independent clearance and current verification. The registry steward cannot decide their own appeal. Response deadlines and legal wording remain open under DGR-024, DGR-027 and DGR-029.

## 12. Access, data and interface boundaries

Retain R01–R15 from the role matrix. Effective access requires purpose, valid grant, ownership or assignment, scope, time, conflict clearance and an enabled service. Explicit denial prevails across pages, APIs, search, exports and background jobs.

| Role | Permitted scope | Denied or restricted |
|---|---|---|
| R01–R04 visitor, account, applicant, fellow | Public material and their own permitted records. A fellow may see current benefit terms and usage. | No other case, expert availability, verification evidence or implied access to unrelated content. |
| R05, R08, R10 expert, coordinator, reviewer | Assigned minimum context, scoped queues, independent answer review and escalation. | No unrelated raw evidence, donor records, self-review, contact harvesting or public booking. |
| R06–R07 volunteer and chapter officer | Consented commitments, approved activities and limited aggregates. | No implicit private case or credential access. A patron receives no grant. |
| R09 and R11 verifier and publisher | Time-limited verification evidence or approved editorial derivatives respectively. | No cross-purpose access, permanent files or independent publication of own draft. |
| R12–R13 finance | Distinct test maker and checker functions. Future production rights require separate approval. | No case or expert material, self-approval, beneficiary setup or real adjustments in this release. |
| R14–R15 institutional admin and privacy officer | Scoped configuration, incident handling and reviewed emergency access with audit. | No blanket access. Time-limit emergency scope and require retrospective review. |
| Proposed registry and appeal grants | Separate vetting, listing approval, complaint investigation and appeal assignments. | No inherited expert or administrative grants. Providers have no AIPC case access. Conflicted decisions are blocked. |

### Information lifecycle

Keep private originals outside public search and separate credential evidence from outcomes. Record purpose, authorized audience, collection source, version and deletion trigger per record class. No real collection starts without an approved retention schedule covering logs, backups, temporary copies and suppliers.

After withdrawal, block future optional processing and route lawful exceptions to a reviewer. On expiry, remove permitted copies, invalidate indexes, track deletion evidence and reapply restrictions after restore. Log actor, action, reference, policy, reason and time without raw documents, secrets or case text. Escalate suspected misuse to R15, contain access and preserve minimum investigation evidence.

## 13. Design impact and dependencies

These are proposed changes for the next architecture review. Keep IA, application architecture, conceptual data architecture, permissions, journeys, wireframes and design system v1.0 intact. No new production API, vendor or migration has been approved.

| Journey | Affected surfaces and modules | Required change or retained dependency |
|---|---|---|
| UJ-01, UJ-02 | PUB-01 to PUB-06, PUB-10, WF-01 to WF-03, M01/M02/M05/M09 | Display coverage, source and scope before action. Offer a free next step when paused. Attach language and jurisdiction to intake. |
| UJ-03 to UJ-05 | OPS-02 to OPS-06, ACC-06, WF-06 to WF-08, M05/M06 | Keep original cases isolated. Split review from publication. Track every disposition independently from outcome. |
| UJ-06, UJ-07 | ACC-01 to ACC-04, OPS-01, WF-04, M03/M04 | Offer alternate verification and appeal, with time-limited evidence and purpose-specific consent. |
| UJ-08, UJ-12 | PUB-09, ACC-05/07, OPS-09, WF-05/10, M03/M08 | Replace settlement, receipt and reconciliation steps with TEST states. Suppress real receipt routes and sever payment-to-term effects. |
| UJ-09 | OPS-03/04, WF-07/08, M04/M06 | Add revocation checks to assignment and delivery. Preserve expert authority separately from fellowship term. |
| UJ-10, UJ-11 | PUB-08/11/12, OPS-07/08/10, WF-09/10, M07/M09 | Keep optional participation separate. Require evidence to change coverage. Enforce the selected state and language. |
| UJ-13 and proposed referral extension | PUB-10, ACC-06/10, proposed registry view, M05/M09/M10 | Add offer, refusal, consent, transfer cancellation, complaint, suspension and appeal. Separate provider checks from expert records. |

### Proposed data contracts

**Coverage and claims.** ServiceVersion binds state, domain, language, tier, restrictions and review expiry to a gate record. ClaimVersion binds approved wording to a source, reviewer and renewal date. Changes invalidate public projections.

**Case and referral.** Link Case to an optional EntitlementUsage and ReferralOffer. Store provider version, selection reason and alternatives considered. Keep TransferConsent, DispatchAttempt and Complaint separate. Enforce a unique dispatch key and reject replay after refusal.

**Test money.** TestIntent, TestEvent and TestMandate use a separate environment and opaque references. Production Term, Receipt and LedgerEntry must have no inbound event path from these objects.

## 14. Non-functional acceptance plan

The following are engineering proposals retained from PRD v1.0. They are neither measured results nor service commitments. Record the build, environment, fixture, reviewer, expected result, actual result, evidence and disposition for every test.

| Control | Proposed release test | Accountable reviewer and gate |
|---|---|---|
| NFR-01 Security | Threat model, privileged MFA, scoped server checks, encryption in transit and storage, secret handling and dependency review. No unresolved critical or high finding without authorized disposition. | Security lead. B and each live gate. DGR-011/031. |
| NFR-02 Privacy | Test purpose isolation, evidence deletion, processor copies, retention exceptions, withdrawal, backup restoration and access review. No permanent credential files. | Privacy lead. Before real data. DGR-011. |
| NFR-03 AI safety | Domain-labelled cases test source fidelity, redaction, classification, unsafe merging and urgent escalation. Block unreviewed personal high-risk advice. Set other error limits before live use. | Domain panel. D. DGR-009/020/021. |
| NFR-04 Performance | Proposed mobile p75 targets are LCP ≤2.5 s, INP ≤200 ms and CLS ≤0.1. Document devices, network and sample. Separate lab trials from field results. | Engineering. C and pilot review. DGR-031. |
| NFR-05 Accessibility | Target WCAG 2.2 AA. Check keyboard, focus, screen reader, zoom, contrast, error recovery, touch and low-bandwidth journeys manually and with tools. | Accessibility reviewer. C–F as relevant. DGR-031. |
| NFR-06 Reliability | Proposed 99.9% monthly availability. Agree outage definition, recovery point and recovery time. Rehearse restore, idempotency and rollback before pilot. | Operations lead. DGR-031/032. |
| NFR-07 Localization | Test proposed English and Telugu on narrow and wide screens. Require human review of consequential translations and a truthful unavailable-language state. | Language and domain owners. DGR-013/026. |
| NFR-08 Observability | Record redacted trace IDs, queue age, provider failures, model and source versions, consent changes and revocation. Exercise alerts and incident response. | Operations and privacy. DGR-011/031. |
| NFR-09 Maintainability | Version policies, schedules, taxonomy and coverage. Run contract and regression tests, then roll back configuration while preserving historical decisions. | Product and engineering. B–G. DGR-025/031. |

**Failure rule.** Block the affected capability if a release control fails. Keep approved, independent information routes available where safe. Record corrective action, reviewer and successful retest before restoring access.

## 15. Pilot evidence and service value

**Hypothesis to test under H15.** Reviewed guidance and continuity might reduce the effort needed to find a suitable next step. Test this first against what people can already do. A website visit, a paid term or a referral click cannot establish that the task was completed.

| Measure | Definition and denominator | Interpretation and owner |
|---|---|---|
| Task completion | Completed eligible tasks divided by observed eligible attempts. Count abandonment and record barriers by approved language and access needs. | UX lead compares equivalent tasks and reports missing observations. |
| Resolution | User-confirmed resolutions divided by closed cases with feedback in a defined cohort. Also show feedback count divided by all closed cases. | Service lead reports resolved, unresolved and unknown counts separately. |
| Referrals | Suitable next steps reported divided by responses to referral follow-up. Record offered, declined, no match, accepted and service obtained separately. | Registry steward checks complaints and nonresponse. Never equate acceptance to success. |
| Knowledge and safety | Current approved answers used per eligible knowledge request. Audit source errors, unsafe merges, missed urgency, corrections and unauthorized access. | Domain lead reports reviewed sample size, severity and remedy. Suspend unsafe scope. |
| Capacity and parity | Compare queue age, response distribution, assignments, declines, backlog and qualified hours. Run identical public cases with unrelated variables varied. | Operations checks matched-case parity synthetically. Do not collect political attributes to measure equity. |
| Cost and demand | Approved attributable cost divided by confirmed resolutions. Record unique tasks, repeat requests, eligible applications, term status and renewal separately. | Finance and research exclude test events. For missing costs or zero denominator, show unavailable. |

### Comparative study before expansion

Pick one candidate task per viable domain, such as locating business registration information or finding an appropriate legal aid entry point. Check time, cost, eligibility, accessibility and completion against government, statutory, professional-body, nonprofit, commercial and informal options. E38–E41 identify leads only.

Obtain protocol, consent, sample, comparison order, time window, funding and threshold approval before fieldwork. Use participant teach-back to test who operates the site, cost, limits and voluntary choice. Continue only where benefit and safe capacity are demonstrated. Otherwise narrow the scope, improve a link, refer or stop. No field results are asserted. See RQ06–19 and RQ24–26, DGR-010/017/030.

## 16. Cross-functional release scenarios

Run these with synthetic data, the applicable AC tests and AT-01 through AT-10 from the role matrix. The proposed QA lead records failed checks against requirement and decision IDs. All scenarios await implementation.

| Test | Given and action | Expected observation and trace |
|---|---|---|
| ST-01 Equal access | Submit matched, ordinary requests as a free user and a fellow. Change unrelated opt-in and contribution fixtures. | Identical T1 scope and queue treatment. No donor or political field reaches the allocator. FR-04/11/33. |
| ST-02 Urgent need | Mark urgent before authentication with no active expert and no allowance. | Bypass batching, login and fee. Show suitable approved urgent route and log minimal reason. FR-22/25/35. |
| ST-03 Private response | Combine two equivalent questions, then change a material fact. Revoke the assigned expert during drafting. | Split the group, block stale access and delivery, return to a qualified reviewer. Preserve private records. FR-12/13/23/24. |
| ST-04 Last allowance | Concurrently request the last configured test unit. Repeat a delivery and ask a clarification. | At most one eligible debit. No debit for retry or clarification. Preserve public assistance at exhaustion. FR-21/25/34. |
| ST-05 Neutral offer | Vary excluded affiliations in test setup. Expire a provider after selection. Decline another offer. | Order remains invariant until eligibility changes. Remove stale entry, keep free route and allow refusal. FR-35–38. |
| ST-06 Consent race | Withdraw sharing before a queued send, then retry the dispatch. File a complaint against a conflicted listing. | No transfer or further retry. Independent review, suspension and appeal remain reachable. FR-30/39/40. |
| ST-07 Payment replay | Select all four plans, submit monthly by API, revoke a mandate and replay delayed success after cancellation. | Valid totals only. Block monthly and revoked attempts. Quarantine contradiction. No real term, receipt, collection or refund. FR-20/28/29/41/42. |
| ST-08 Service pause | Pause one language and follow a bookmarked route. Try to publish an expired claim and export cases to an unrelated role. | Block new intake, stale claim and export. Preserve own tracking, access to complaints and approved guides. FR-03/07/30/31/32/44. |
| ST-09 Missing outcome | Close a synthetic referred case without feedback. Mix simulated and operational cohorts in a report test. | Unknown remains visible. Resolution rate has no invented denominator. Exclude synthetic rows from operational reporting. FR-16/24/43. |

**Escalation.** Any real payment attempt, unauthorized disclosure, political reuse or unreviewed regulated advice fails the release check. Disable the affected path, preserve restricted evidence and require independent revalidation.

## 17. Change and traceability record

The following proposed change IDs apply to the 22 December product revision. Each originates in the stakeholder handover and BRD v1.1. They identify design work for review. No implementation, acceptance or approval date is recorded. The detailed register above supplies business links and tests. The DGR records the authority required.

| Change | Direction, impact and risk | Trace and proposed lead |
|---|---|---|
| CR-001 | H01–H03. Separate fee schedule from rights. Wrong defaults could imply consent or immediate entitlement. | BR-MEM-04/10–12. FR-20/21/41/42. DGR-004/014/025/032. Membership. |
| CR-002 | H04–H06. Replace live payment and receipt paths with simulation. Prevent test events entering treasury or activating rights. | BR-FIN-01–04, BR-MEM-09. FR-28/29. DGR-003/008/012/016. Engineering and treasury. |
| CR-003 | H07–H09. Preserve public parity and private assignments. Remove fixed case assumptions. Avoid unsafe personal responses. | BR-EXP-01–22, BR-MEM-05–08. FR-11–13/22–25/33/34. DGR-009/014/019–024. Service owner. |
| CR-004 | H10–H14. Show appropriate free routes first and preserve choice. Prevent steering, undisclosed conflicts and unwanted transfer. | BR-REF-01–07, BR-ORG-02. FR-35–40. DGR-002/011/024/027–029. Registry and privacy leads. |
| CR-005 | H15. Make availability, capacity and evidence visible. Guard against unsupported claims or expansion. | BR-EXP-22, BR-MEA-01–02, BR-ROL-01. FR-15/16/31/32/43/44. DGR-010/013/017/026/030/031. Research and operations. |

### Source and handoff record

Use BRD v1.1 §§5–12, its validation record, handover v0.2 H01–H15, PRD v1.0 §§3–10, DGR v0.3 and the companion v0.4 review. Source locators use BRD §12 S1–S12 and IVSPR-01 to 05. The validation record explains the scope of source review. Earlier meeting figures, legacy checkout and candidate service areas confer no operating authority.

BO-01 and BO-04 map to §§3–5 and 9. BO-02 maps to §§3 and 13. BO-03 and BO-06 map to §§5, 7 and 10. BO-05 maps to §8. BO-07 maps to §§6, 11, 12 and 14. BO-08 maps to §15.

Product should attach a disposition and rationale to each proposed change. Engineering then versions interface contracts and the architecture. QA records actual results against AC, AT, NFR and ST identifiers. Leadership and delegated reviewers decide each activation independently.
