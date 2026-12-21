# All_India_Professional_Congress_MoM_PRD_Draft.docx

> **Internal research source / meeting or strategic proposal — NOT approved requirements, verified outcomes or public-facing messaging.** This is extracted text for continuity and citation only. Original: [Drive document](https://drive.google.com/file/d/12ibQrrUe5tm6ih8uh7T1gosRq6jgiPV4/view). Extracted 21 December 2026; visual elements and table structure may be lost. Avoid publication, direct external sharing and political profiling.

---

MEETING RECORD  +  PRODUCT REQUIREMENTS
All India Professional Congress
Website Revamp
Minutes of Meeting and PRD Foundation  •  Version 0.1
Prepared from the meeting transcript dated 29 October 2026. This is a requirements baseline for review, not a formally approved specification.
Product intent: evolve an event / announcement website into a free, credible resource and community platform where professionals can find guidance, join relevant groups and obtain expert help.
MEETING
DETAIL
Date / time
29 October 2026, 10:04 AM (as recorded in transcript)
Duration
53 minutes 54 seconds
Participants heard
Anil Yerupula; Praneeth
Stakeholders referenced
Madhu Yaski / Yashki (name spelling to confirm); Mahesh and other organizational contacts
Source
All India Professional Website Revamp – meeting transcript, 49 pages
Document status
Draft – discussion-derived; requires business, product and technical approval
How to use this document
Sections 1–3 record the discussion and observed pain points. Sections 4–10 convert the discussion into candidate product requirements, workflows, milestones, dependencies and acceptance tests. Items are deliberately labeled as direction, proposed scope, or open decision; no delivery commitments are implied.
Reference timestamps are approximate locations in the supplied transcript. Existing-site defects and membership figures are participant reports, not independently verified audit findings.
1. Executive meeting summary
The participants discussed a substantial revamp of the existing Professional Congress website, which currently emphasizes organization-related news, events and membership. The proposed future state is a multi-profession information hub: visitors can browse practical, stepwise guides and official reference links without registering; verified members can view full expert discussion threads, ask questions and join local or subject-specific groups. Expert panels would answer, delegate and monitor requests. A mobile experience, event communications and reporting for organizational leaders were also discussed. [00:36–07:25; 13:49–21:59; 42:03–50:48]
Primary outcomes
01  Lead with practical value, not just a membership appeal: publish useful professional guidance, checklists and authoritative resource links.
02  Structure content and discussions by profession, specialization and geography; initially consider law, medicine, engineering / IT and chartered accountancy.
03  Keep public how-to knowledge accessible; require free verified membership for expert-led discussion participation and access to detailed archived answers (exact boundary to approve).
04  Establish expert / committee roles and a system to route, notify, delegate and track questions.
05  Investigate critical registration and login issues, outdated presentation, broken/partial pages and security concerns before a technology decision.
06  Use category panels to seed legitimate, expert-reviewed Q&A content; eventually add event and community participation, analytics and mobile support.
Decision status
The meeting contains broad alignment on the vision and a number of proposals. It does not record a signed scope, approved budget, named implementation owner, agreed technology stack, timeline, or formal stakeholder acceptance. The document therefore distinguishes candidate requirements from confirmed commitments.
2. Existing website: reported problems
AREA
REPORT / OBSERVATION
VALIDATION NEEDED
Enrollment / OTP
A participant described OTP delays of roughly 15 minutes and a code that had expired before use; another did not receive OTP during the call. [23:47; 31:22; 38:29]
Repeat test on devices, networks and providers; measure delivery, expiry, retries and failure rate.
Login / usability
Registration and subsequent login were described as slow or unreliable. [38:29–39:08]
Reproduce full login journey; record response times, errors and accessibility issues.
Visual design / performance
Site described as static and dated, with low-quality images, slow loading and weak visual hierarchy. [38:07–39:22]
Responsive design, media quality and Core Web Vitals baseline.
Content relevance
Participants said the information largely covers past activities and speeches rather than practical professional guidance. [39:22–40:11]
Inventory current pages and content gaps by profession.
Navigation / completeness
Some links or pages seemed inactive or only partly working during screen review. [40:11–41:14]
Crawl and manually test all routes and forms.
Security / governance
Publicly discoverable admin access and unknown data-storage practices raised concerns. This does not by itself establish an exploitable flaw. [41:20–42:03; 43:21–46:46]
Authorized security assessment and access / data-flow review.
Do not publish these statements externally as verified vulnerabilities or use unapproved penetration testing. A written authorization, scope and rules of engagement are prerequisites to any security assessment.
3. Discussion themes and alignment
TOPIC
DISCUSSION OUTCOME / POSITION
STATUS
Purpose
Professional-first platform with useful information, networking, expertise and events; party / organization information remains present but is no longer the only value proposition.
Direction aligned
Public vs member
Publish foundational how-to guidance openly; detailed threads and questions were proposed as member benefits.
Direction aligned; access rules open
Membership
No payment proposed; verify telephone number and email, collect relevant professional and regional information.
Proposed; privacy design required
Category panels
Expert, senior member, committee and regional roles to support topic-specific groups.
Proposed operating model
Q&A inventory
Start with common questions, expert-authored answers and questions sourced from real professional discussions; AI-generated draft ideas were mentioned.
Proposed; editorial safeguards needed
Events / engagement
Events and professional discussions could support knowledge collection, community activity and feedback.
Proposed
Technical solution
A rebuild, migration, encryption and stronger security were advocated; current hosting / architecture not confirmed.
Options to evaluate
Mobile
Mobile app or mobile-centric alerts for experts and members, especially unanswered / delegated queries.
Proposed future scope
Reporting
View panel engagement, unresolved requests, member growth and participation.
Proposed
Organizational outreach
Segmented notices and events were discussed, including civic / political campaigns.
Requires consent, governance and legal review
4. Proposed product definition
Product statement
A trusted, free-access professional resource and membership community that helps professionals in India discover relevant procedures, navigate official resources, connect with domain experts and participate in moderated professional discussions and events.
Intended user roles
ROLE
PRIMARY USER NEED
Public visitor
Find practical professional guidance and official links without signing up.
Verified member
Join sector / local groups, search complete discussion threads, ask and answer questions, follow updates.
Subject-matter expert / panelist
Receive relevant queries, post credible answers, delegate and receive notifications.
Group / regional lead
Manage membership or category scope, assign coverage, monitor unresolved queries and participation.
Content editor / moderator
Publish curated resources, validate links, review AI drafts, oversee discussions and reports.
Organization administrator
Manage roles, categories, community, events, consented communications and aggregate performance.
Illustrative information architecture — proposed
Home → Explore professions → Category landing page → Practical guides / resources → Relevant FAQs and discussion previews → Join / sign in → Community groups → Full discussion or ask an expert. Separate paths for Events, About / Leadership, News / Updates, Member Profile, and Admin / Panel Workspace. [01:50–05:30; 13:49–21:59; 42:03–43:21]
5. Functional requirements — development backlog
Priority recommendation: P0 = foundation / blocker; P1 = first usable release; P2 = later phase. Priorities are suggested for planning and have not been approved by stakeholders.
ID / PRI.
FEATURE
CANDIDATE BEHAVIOR / SCOPE
FR-01
P0
Audit the existing site
Document current sitemap, components, user journeys, defects, performance, search visibility, hosting, data sources and administrative access.
FR-02
P0
Reliable authentication
Make OTP delivery, resend, expiry, rate limits, recovery and login understandable and measurable. Verify telephone and email if both are mandatory.
FR-03
P0
Security / permissions
Apply least privilege and secure authentication, encrypted transport, data protection, audit logs, backup and vetted admin workflows.
FR-04
P1
Modern responsive UI
Create accessible, high-quality mobile / desktop layouts, navigation, images, search and site information hierarchy.
FR-05
P1
Profession taxonomy
Support top-level domains and expandable specialties, with relevant geographic and regional group associations.
FR-06
P1
Public guidance library
Provide searchable, structured how-to guides with ordered steps, prerequisites, authoritative external links and last-reviewed date.
FR-07
P1
Content operations / CMS
Create, review, approve, edit, version, expire and retire content; support broken-link checks and source attribution.
FR-08
P1
Membership profile
Offer free sign-up, verified contact details, profession / interests, location fields and privacy / communications preferences.
FR-09
P1
Member community / forums
Allow members to join allowed groups, create threads, reply, discover related questions and report inappropriate content.
FR-10
P1
Public discussion preview
Show SEO-appropriate public thread title / question teaser; gate member-only replies based on approved privacy / discoverability rules.
FR-11
P1
Ask-an-expert journey
Place contextual expert-help action near relevant guides; route unauthenticated users through sign-up, then return them to the question.
FR-12
P1
Panel roles / routing
Maintain category / region experts and leads; assign questions, notify relevant panelists, allow delegation and maintain accountability.
FR-13
P1
Moderation / answer quality
Record answer author and source, handle unanswered or incorrect advice, review escalations and flag regulated advice for expert review.
FR-14
P1
Events and announcements
Publish event information; allow authorized group leads to notify relevant opted-in groups and manage participation as agreed.
FR-15
P2
Expert activity reporting
Track incoming queries, answered / delegated / unattended counts, response latency and activity by category / panelist.
FR-16
P2
Community / content analytics
Report verified membership, active users, guide use, searches, funnel conversions and unresolved content needs.
FR-17
P2
Mobile app / push support
Provide a future mobile experience for group alerts, expert responses, delegation and event updates; API and event design can start earlier.
FR-18
P2
Assisted content discovery
Evaluate curated ingestion or on-demand link discovery; require provenance, quality checks and editorial approval before publication.
6. Key end-to-end workflows
Workflow A — visitor discovers knowledge and becomes a member
1  Visitor lands through search or category navigation on a public step-by-step guide or question preview.
2  Visitor sees official links, prerequisites and general guidance without forced registration.
3  For detailed expert discussion or a new question, visitor selects “View expert discussion” or “Ask an expert.”
4  System requests free registration / login with required contact verification, collects necessary profile / location details and requests valid consents.
5  System returns the member to the original question, expert thread or matching group; member can read or participate subject to moderation.
Acceptance examples: navigation should preserve the original destination; expired OTPs should be clearly explained and recoverable; guest pages must not leak private answers through snippets or metadata.
Workflow B — question assignment, answer and delegation
1  Authenticated member submits a question tagged to a profession, topic and, where appropriate, geography.
2  System assigns the query to the relevant group / panel and notifies designated members via approved channels.
3  Panelist can answer, delegate to another authorized panelist, or leave the request pending; unanswered is an observed system state, not necessarily an “Ignore” button.
4  Delegated query retains a single accountable owner and a visible status / history. The member receives updates as defined by policy.
5  Authorized leads review response time, unresolved items, delegation frequency and unaddressed questions to rebalance coverage.
Acceptance examples: every request has traceable status and assignment history; delegates receive an alert; the admin view distinguishes no response, delegated, answered and closed. Response time targets remain TBD. [05:30; 49:02–51:12]
Workflow C — knowledge creation / refresh
1  Content editors and recruited experts identify common professional scenarios, recurring member questions and issues raised during professional meetings.
2  Draft content may be assisted by research or AI question suggestions, but expert verification and source checking occur before publication.
3  Publish open step-by-step material; retain moderated, member-specific discussion where approved.
4  Review links, legal / procedural changes, inaccurate answers and obsolete content on a documented cadence.
Important: do not invent real conversations, impersonate members, automatically copy copyrighted sites, or publish AI-generated procedural advice without review.
Workflow D — event / group update
1  Authorized organizer creates an event with topic, location / audience, registration and event details.
2  Approved group administrators share it with members who meet transparent group / location criteria and have opted into that communications category.
3  Members can view event details, respond to an invitation where supported, and contribute questions or post-event feedback.
4  Aggregate participation insights feed organizational dashboards; sensitive individual-level data access is restricted.
7. Non-functional, privacy and operational requirements
AREA
DEFINITION / DESIGN CONSTRAINT
Security assurance
Begin with written-permission review of authentication, authorization, admin surfaces, session lifecycle, APIs, data flows and dependencies. No unauthorized penetration tests.
Privacy & lawful use
Define purpose, data minimization, retention / deletion, individual rights, permission boundaries and role-level access. Treat professional / regional information as personal data when linked to identities.
Political outreach consent
Do not assume that a member joining for professional advice consents to political campaign messages. Provide clear purpose notices and distinct, revocable marketing / event communication choices; obtain legal review.
Expert credentials
Verify panelists through administrator approval and appropriate professional evidence; phone / email OTP only verifies contact possession, not expertise.
Reliable messaging
Use a reliable SMS / email delivery service, limit repeated OTP attempts and monitor abuse and costs. Clarify whether WhatsApp or app push is approved.
Availability / scale
Set targets from validated traffic, growth scenarios and budgets. Large member / daily registration projections discussed were speculative, not delivery estimates.
Data governance
Discover current database, ownership and backups. Decide whether to migrate, clean / deduplicate, preserve consent state and offer existing-member reactivation.
Accessibility / languages
Define supported languages, WCAG target and assisted / low-bandwidth mobile experience before design sign-off.
Search & indexing
Create indexable useful public guidance; prevent indexing of member-only discussion bodies and personal data; apply canonical URLs and moderation policies.
Content trust
Cite official or reputable sources with review date; distinguish informational guidance from personalized medical, legal or financial advice.
8. Delivery plan — recommended, not approved
PHASE
DELIVERABLE
EXIT / GATE
0. Discovery + safety
Access / ownership review; site and data audit; OTP triage; authorized security test; inventory content / panels; architecture options and operating budget.
Approved baseline, access rights and scope; reproducible problem report.
1. Public platform + membership
Design system, responsive website, taxonomy, search, CMS, public guides, consent-aware sign-up / login and existing-member plan.
Working end-to-end open-guide → verified-member journey.
2. Communities + experts
Topic / location groups, threaded Q&A, expert onboarding, assignments, delegation, moderation, notifications and initial expert-reviewed knowledge base.
Live pilot with staffed panels, real questions and accountable answers.
3. Engagement + measurement
Events, permissions-based notifications, management dashboards, content analytics, response and moderation metrics.
Demonstrable content quality, participation and response reporting.
4. Mobile and scale
Mobile app (if approved), broader verticals / regions, optimization and capacity improvements.
Approval of adoption case, app scope and operating readiness.
Dependencies run in parallel: establishing expert / committee availability, approving membership and messaging policies, securing lawful access to existing data, and preparing an editorial plan. Technology migration is an architectural decision, not a prerequisite established by the transcript.
9. Success metrics and testable release conditions
Suggested product KPIs (baselines first)
DIMENSION
POSSIBLE METRIC
NOTE
Acquisition
Organic sessions; public guide landings; new verified members; signup completion / abandonment.
Need current analytics and accurate membership count.
Authentication
OTP delivery success / time; invalid / expired OTP; resend and login failure rates.
Set service levels after technical assessment.
Knowledge value
Guide views; valid link rate; guide helpfulness; search-to-answer success.
Content usefulness is not equivalent to raw traffic.
Expert service
Median time to first response; unanswered aging; answered / delegated / closed questions; member satisfaction.
Agree reporting and response targets with panel leads.
Engagement
Monthly active members; active groups; event registrations / participation; return visits.
Avoid vanity targets and double counting.
Trust / safety
Verified panelists; escalations resolved; access violations; consent / unsubscribe handling.
Report without exposing unnecessary individual details.
Candidate acceptance checks for the first release
A new visitor can find a profession, open a complete public guide and follow valid external reference links without registration.
A new user can register, verify required contact methods and return to the exact gated action without losing context.
An existing eligible member can sign in or recover access without requiring duplicate registration.
An authenticated member can join an authorized group, open a member thread and create a new question.
An approved expert can receive an assigned question, answer or delegate it; the action is visible in an auditable status history.
An editor can update an outdated procedural step and show its source and review date.
A user without privileged access cannot read member-only or admin data through page URLs, APIs or search engines.
The product team can view credible enrollment and response metrics with appropriate authorization.
10. Key decisions and questions requiring approval
DECISION
QUESTION / REQUIRED INPUT
Platform identity / governance
Who legally owns and administers the domain, website, member records and content? Who can sign off functionality and security access?
Business objective
Is the primary aim professional assistance, community building, civic consultation, organizational events or a combination? What balance is acceptable?
Initial verticals / geography
Will launch use law, medicine, engineering / IT and CA? Which states / regions and specialties?
Membership rules
Are both email and phone mandatory? What profile / location data is necessary? Are existing users automatically migrated?
Content paywall / preview
Exactly what is public, what is member-only, and what is indexed by search engines?
Panels / moderation
Who recruits / vets / trains experts, provides coverage and approves answers? What are response commitments and escalation steps?
Communication / consent
Which messages are professional, informational, event-related or political? Who may send them, by which channels, and under what consent?
Technical ownership
What is the current stack, source code access, database schema, cloud hosting, backup and OTP vendor? Rebuild or incremental refactor?
Mobile scope
Is a separate mobile app necessary in the first release, or is a mobile-first web platform sufficient initially?
Budget and operations
Who will fund OTP, hosting, moderation, security operations, content publishing and ongoing support?
Targets
What are verified member count, current visitor data and realistic 3 / 6 / 12-month objectives?
11. Action register
Owners below are suggested parties to confirm, not assignments formally accepted during the meeting.
ACTION
SUGGESTED OWNER
OUTPUT
Prepare a presentation: current site deficiencies, product vision, operating model and proposed phased approach.
Project proponents (Praneeth / Anil)
Stakeholder concept / approval deck
Repeat registration and login tests and document reproducible evidence.
Technical discovery lead — TBD
Defect log and authentication baseline
Obtain written technical / security assessment authorization and review current infrastructure and data security.
Site owner + security lead — TBD
Scoped security assessment and remediation priorities
Request verified member counts, analytics, content inventory, source code / data ownership and existing role map.
Stakeholder liaison — TBD
Current-state evidence pack
Seek stakeholder confirmation of panelists and category leadership; begin with core four professions.
Organizational leadership — TBD
Panel roster, responsibility / coverage matrix
Run expert interviews or workshops to gather high-value FAQs and step-by-step topics.
Editorial lead + panel representatives — TBD
Seed knowledge backlog
Map information architecture, user roles, workflows and initial wireframes.
Product / UX lead — TBD
MVP prototype / revised PRD
Define data-use notices, consents, retention, membership terms and outreach governance.
Legal / privacy owner — TBD
Approved policy and consent model
Select architecture, OTP provider, hosting and migration strategy after discovery.
Engineering lead — TBD
Technical design and implementation estimate
Agree measures of success, scope, timeline, operating responsibilities and sign-off.
Product owner + sponsor — TBD
Approved release charter
12. Risks, assumptions and traceability
Primary risks
No clearly appointed product owner or delivery authority; participants discussed obtaining a formal organizational designation. [35:52–38:07]
Seeding empty forums may create poor early experience unless real experts commit to answering and maintaining quality. [22:22–27:33]
Publicly indexable Q&A previews may inadvertently disclose sensitive user questions; confidentiality design is needed. [15:57–21:59]
Identity, location and interaction data could be reused outside members’ expectations unless uses and consent are explicit. [11:43–17:11; 28:10–31:12]
Rebuild / migration proposals, SMS costs, member volume and very large growth forecasts cannot be accepted without evidence. [31:24–33:19; 44:32–48:03]
Regulated expert advice (medicine, law, tax) requires content governance, disclosures and corrections.
Assumptions — validate before implementation
This document assumes the existing domain will continue, public guidance remains free, authenticated experts are organization-approved, and technical/legacy data access can be obtained lawfully. None is a confirmed engineering or contractual commitment.
Transcript reference map
TIME IN TRANSCRIPT
MOST RELEVANT SUBJECT
00:36–07:25
Vision; category information; resource guides; expert panels; delegation; events.
08:08–16:32
Value-first membership growth; professional startup / law examples; registration and Q&A.
16:32–21:59
Public previews and gated detailed discussions; user journeys; searchable thread archives.
22:03–27:53
Existing members, proposed first professions, expert seeding, meetings and initial FAQs.
28:10–33:46
Audience engagement and campaigns, member data, OTP failures and messaging costs.
35:52–43:21
Governance / mandate; current-site shortcomings; architecture and vertical expansion.
43:21–48:03
Data security, performance measurement, technical migration proposal and mobile support.
48:09–53:54
Panel accountability, delegation metrics, presentation objectives and possible commercial / organizational arrangements.
Note on figures: “2 lakh” members and numerous proposed growth / conversion figures were mentioned as informal examples, not audited counts or forecasting. Proposed “free build” and organizational designation discussions were exploratory; no agreement is recorded. [27:53; 33:46–38:07; 47:44–53:54]
END OF DISCUSSION-BASED MOM / PRD FOUNDATION
