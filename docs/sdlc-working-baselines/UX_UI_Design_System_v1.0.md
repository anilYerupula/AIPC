# AIPC_UX_UI_Design_System_v1.0.docx

> **Reference copy — extracted text, not a replacement for the original formatted document.** [Google Drive working baseline](https://drive.google.com/file/d/10ic7gD8sW2qbEkDnzf-m82iFupdDF7Ut/view), retrieved 21 December 2026. Formatting, tables, imagery and pagination may be altered or omitted. Not evidence of formal approval.

---

PRODUCT DEFINITION / SOLUTION DESIGN
UX/UI Design System
Design tokens, interaction patterns, accessibility and component specification
Version 1.0  |  10 December 2026  |  Draft working baseline for project-team review
All India Professionals’ Congress (AIPC). Inherits the BRD, PRD, Information Architecture (IA), User Journeys (UJ), Application Architecture (ARC) v1.0 and DGR v0.3. Design recommendations are not institutional approval or production authorization.
1  Design direction
Public-service first: accessible, task-oriented, neutral in service delivery and transparent about institutional affiliation. One responsive design system for public, account and scoped operations. Proposed style: restrained navy, off-white and muted green, with saffron only as an accent. No brand approval or official logo use implied; obtain authorized assets before release.
Principle
Design consequence
DS-P01 Clarity
Task labels (“Find guidance”, “Ask a question”), not generic jargon or promises.
DS-P02 Trust
Display affiliation, sources, review date, jurisdiction and limits; no invented testimonials or metrics.
DS-P03 Privacy
Use own/assigned views; hide unnecessary personal details; enforce authorization in backend.
DS-P04 Inclusion
Mobile-first, keyboard and screen-reader ready; English/Telugu proposal; allow diverse professions.
DS-P05 Predictability
Consistent forms, status vocabulary, error recovery and approval patterns across modules.
Baseline: IA WF-01–10 and UJ-01–13; proposed WCAG 2.2 AA target (PRD NFR-05); NFR-04 performance and NFR-07 localization. All tokens and component IDs are new proposed design decisions.
2  Foundations and design tokens
Token values are proposed; use semantic names in implementation rather than hard-coded colors.
Token
Value
Usage
color.brand.primary
#18334E
Header, primary action, strong text
color.canvas
#F4F3EF
Page background
color.surface
#FFFFFF
Cards, forms, content
color.text
#243647
Body text
color.muted
#526577
Secondary text on light surfaces
color.success
#397451
Confirmed status, success text
color.accent
#D99546
Decorative accent only; dark text
color.error
#A62D35
Error text and icon
color.border
#CBD5DF
Decorative separators; stronger control boundary
color.control
#64778A
Input outlines, focus contrast support
Typography and spacing
Font: system sans-serif stack, with approved Telugu-capable fallback (font choice pending device testing). Body 16px / 1.5; secondary 14px / 1.5; page title 32px desktop / 26px mobile; section 24px / 20px; label 14px medium. Do not reduce critical text below 14px. Spacing scale 4, 8, 12, 16, 24, 32, 48, 64px; radius 6/10px; subtle borders; no ornamental shadows. Use 44px preferred touch targets and visible focus.
3  Responsive layout and navigation
Layout values are proposals; verify actual content and language at representative viewport widths.
Viewport
Grid / behavior
320–599px
4 columns, 16px gutters/margins; stacked forms, compact menu, single main task.
600–1023px
8 columns, 20px gutters; two-column cards when space permits.
1024px and above
12 columns, 24px gutters; public content max-width 1200px; reading column ~70 characters.
Internal workspace
Desktop sidebar and table; small-screen summary cards or labeled scroll region, not hidden data.
Public shell
Header: AIPC identity and explicit Congress affiliation, language, sign-in, menu. Navigation: Knowledge, Assistance, Schemes, Domains, About, Events, Fellowship, Help. Footer: institution, contacts, grievance, privacy, accessibility and service limitations. Avoid burying public knowledge behind enrollment.
Account and operations shell
Account navigation: overview, profile, verification, fellowship, requests, receipts, privacy and approved participation. Internal shell: role context and scope selector, task queue, item detail, audit reference and safe sign-out. Never show unauthorized links as a substitute for server-side denial. Breadcrumbs and safe return paths remain consistent.
Localization
Language switch preserves route and safe form state where supported. Store locale separate from jurisdiction. Allow 30%+ expansion in layouts as a test assumption; no text embedded in graphics. Review consequential translations by qualified humans; display source language when translation unavailable.
4  Component library — public and account
Component IDs map to WF packages; every interactive component requires keyboard and assistive technology testing.
ID / component
Anatomy and behavior
Usage
DS-C01 Button
Label + optional icon; primary, secondary, quiet, danger; disabled/loading/focus states; prevent double submit.
All WF
DS-C02 Search/filter
Visible label, query, clear, filters, count/status, no-result text; accessible suggestions.
WF-01/02
DS-C03 Knowledge card
Title, summary, domain, scope, review date, content type; link to detail.
WF-01/02
DS-C04 Source/limits panel
Authority, official URL, version/date, jurisdiction, reviewer where permitted, correction link.
WF-02/08
DS-C05 Form field
Label, helper, required indicator, validation, inline error and summary; no placeholder-only label.
WF-03–05
DS-C06 Stepper
Current/complete/remaining text; preserve permitted inputs, back and resume.
WF-04/05
DS-C07 Status chip
Text plus icon; semantic color secondary; pending ≠ settled, delivered ≠ resolved.
WF-05/06
DS-C08 Case timeline
Chronological events, state, timestamps, source/answer link, next action. Own-case only.
WF-06
DS-C09 Empty/error panel
Plain explanation, retry or referral, accessible announcement; no sensitive details.
All WF
DS-C10 Receipt/term summary
Amount, term, expiry, transaction status, receipt link and dispute path; no payment credentials.
WF-05/06
5  Component library — internal operations
Role-scoped access must be enforced at API and data projection, not merely in visual components.
ID / component
Anatomy and behavior
Usage
DS-C11 Queue table
Scope, search, safe sorting, status, age, row detail, paging; no unrestricted export.
WF-07–10
DS-C12 Scope selector
Explicit active role, geography/domain; show scope in action summary. No unauthorized union.
WF-07–10
DS-C13 Cluster comparison
Redacted summaries, material facts, risk and jurisdiction; confirm/split/merge with reason.
WF-07
DS-C14 Expert capacity
Internal scope, approval and private availability; accessible only to authorized coordinator.
WF-07/08
DS-C15 Review checklist
Sources, scope, risk, privacy, accuracy; reason on return/reject; independent approval.
WF-08
DS-C16 Approval dialog
Action, affected record, reason, irreversible consequence, maker/checker context.
WF-08–10
DS-C17 Version history
Version, status, effective/review dates, correction reason and permitted reviewer.
WF-08/10
DS-C18 Metric tile
Label, count, denominator, period, missingness; suppress small groups; no political score.
WF-09/10
DS-C19 Grievance panel
Reference, assigned handler, state, next action, appeal; minimum data.
WF-06/10
DS-C20 Notification
Safe status text and authenticated link; separate optional preferences; no case payload.
WF-05–10
Microcopy examples: “Your payment is pending verification”; “Guidance delivered — tell us whether your issue is resolved”; “We do not have an authorized expert for this issue.” Avoid “guaranteed approval”, “expert available now” and political obligation language.
6  Accessibility, interaction and handoff
Control
Design acceptance
Contrast
Proposed WCAG 2.2 AA: normal text 4.5:1, large text 3:1; relevant non-text contrast 3:1. Test actual state/background pairs. Accent is not white-text action.
Keyboard / focus
Logical order, focus visible and not obscured, skip navigation, escape dialogs, restore focus.
Forms / status
Programmatically associated labels, clear required fields, error summary, live status announcements where appropriate; do not rely on color.
Responsive / motion
Reflow at 320 CSS px for applicable content; zoom/text resizing; reduced motion; no auto-advancing critical content.
Content / language
Plain language, meaningful headings, link labels, alt text for meaningful graphics; correct language tags.
Security / privacy
No sensitive data in public UI, URLs, notifications or telemetry; safe empty/deny states; prevent duplicate consequential actions.
Performance
Avoid large decorative assets; measure proposed p75 LCP ≤2.5s, INP ≤200ms, CLS ≤0.1; no performance claim without testing.
Handoff checklist
High-fidelity design must implement token usage, all component states (default, hover, focus, disabled, loading, error, success), desktop/mobile variants, synthetic content, and traceability to WF/IA/UJ/FR IDs. Validate against role matrix, contrast, keyboard, screen-reader and language layout tests. Record changes with rationale; update component versions and dependent screens.
Limitations: no actual brand assets, font licence check, production component code, validated accessibility audit, user testing or high-fidelity designs yet. Institutional policy gates remain DGR v0.3. Approved palette and exact copy require project-team review.
