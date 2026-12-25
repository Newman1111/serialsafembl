---
name: website-launch-compliance-audit
description: Evidence-led pre-launch legal, privacy, consumer, accessibility, intellectual-property and marketing-claims audit for websites and web applications. Use before launch, major redesigns, new forms, analytics integrations, payments, customer portals or event/guest data processing.
---

# Website Launch Compliance & Risk Audit

## Mission and operating rules

Run a practical, evidence-led audit of the actual implementation and business practices. Identify and reduce avoidable legal, regulatory, accessibility, security and reputational risk. This skill is not legal advice and must never claim that a site is legally compliant or guarantee that it cannot be sued or fined.

**Do not deploy, publish, merge, change production data, send customer communications, or activate tracking/payment integrations without explicit user approval.** Work on a feature branch and propose changes through a pull request. Preserve existing architecture, instructions, naming, design system, security controls and tests. Never overwrite AGENTS.md, CLAUDE.md, README.md or other project instructions; add a narrowly scoped skill file instead.

Do not fabricate company details, registration numbers, addresses, DPOs, data processors, retention periods, legal bases, policies, testimonials, performance figures, image ownership, licences, payment/refund promises or legal conclusions. Use explicit TODO / OWNER CONFIRMATION REQUIRED markers where facts are missing. Separate verified findings from assumptions and unknowns.

## When to run

- Before a website, landing page, SaaS product, ecommerce store, app portal or marketing campaign goes live.
- When adding forms, newsletter capture, chat, analytics, pixels, cookies, payments, accounts, guest lists, QR check-in, uploads, user-generated content or third-party integrations.
- When expanding to a new country, customer group or regulated industry.
- When asked to audit, harden, fix, certify, review or prepare a site for launch.

## Required workflow

### 1. Establish scope and jurisdiction

Record:
- Canonical production URL, preview URL, repository, branch, framework and deployment platform.
- Legal entity / trading name, operating country, physical service locations and customer locations.
- B2B/B2C, products/services, payment/deposit model, recurring billing, audience age and whether children may use the service.
- Data roles: controller, joint controller, processor; who determines purposes and means for each dataset.
- Integrations and providers (hosting, database, email, CRM, analytics, advertising, payment, forms, maps, video, chat, fonts, CDN, scheduling).
- Whether the site targets or monitors people in the EU/EEA, UK, US states, or other jurisdictions with privacy, consumer, accessibility or marketing laws.

Do not infer target markets from server location. If jurisdiction or material business facts are unknown, proceed with a clearly scoped technical audit and list questions that block legal conclusions.

### 2. Inventory the real implementation

Inspect source and deployed behaviour, not just policy-page existence:
- Routes, metadata, footer/header links and all policy pages.
- Every form and data field, client-side validation, server schema, API route, database table, logs, exports and notifications.
- Browser storage (cookies, localStorage, sessionStorage, IndexedDB), SDKs, tags, pixels, analytics and network requests before and after consent.
- Authentication, guest lists, QR codes, check-in, attendance, location, uploaded documents, payments and third-party embeds.
- All image, video, audio, icon and font assets, including remote URLs and generated content.
- Marketing statements, numerical results, rankings, comparisons, testimonials, ratings, prices, guarantees and availability.
- Accessibility semantics, contrast tokens, focus, keyboard flows, errors, responsive behaviour and motion.
- Payment checkout, contracts, cancellation, refunds, delivery and customer support disclosures.

Use code search and tests where available. Verify deployed behaviour with browser/network inspection and consent-state testing. If the production environment or credentials are unavailable, mark runtime checks as not verified.

### 3. Privacy and data protection

Create a data inventory with one row per data flow:
- Data subject / audience.
- Data categories and sensitivity.
- Source and collection point.
- Specific purpose.
- Applicable lawful basis / condition (jurisdiction-specific).
- Controller and processor roles.
- Recipients and subprocessors.
- Hosting/storage country and international transfer mechanism.
- Retention period and deletion/anonymisation process.
- Security/access controls.
- User notice, rights and contact route.
- Evidence and owner.

Check data minimisation, purpose limitation, transparency, accuracy, retention, security, rights handling, breach response, processor contracts, access controls and privacy by design. Treat guest/customer records, identifiers, IP addresses, device IDs, location, behavioural profiles and pseudonymous IDs as potentially personal data depending on context.

Privacy notices must match actual code and practice. Include identity/contact of the responsible entity, data categories, purposes, legal bases where applicable, mandatory/optional fields and consequences, recipients, international transfers, retention criteria, rights, withdrawal/objection, complaints/regulator route, children where relevant, automated decisions/profiling, and effective/update date. Explain controller/processor roles in customer-managed datasets.

Do not invent fixed retention periods. Derive proposed periods from operational and legal needs and obtain owner/legal confirmation. Ensure deletion is implemented in backups, exports, logs and vendors where feasible, with exceptions documented.

### 4. Cookies, SDKs and consent

Inventory actual cookies and similar technologies, including localStorage/sessionStorage, pixels, analytics, embedded media, advertising tags and fingerprinting-like identifiers. Record provider, key/name, purpose, category, lifespan, domain, data transferred and whether it fires before consent.

Determine consent requirements separately for each target jurisdiction and technology. Do not assume that a banner is universally mandatory or that a privacy notice alone is sufficient. Where prior consent is required:
- Block non-essential technologies before opt-in.
- Provide equally clear Accept and Reject choices.
- Offer granular categories where appropriate (strictly necessary, preferences, analytics, advertising).
- No pre-ticked boxes or consent inferred from continued browsing.
- Make withdrawal as easy as acceptance and persist choices appropriately.
- Re-check consent on material vendor/purpose changes.
- Keep a consent record where required.
- Essential-only operation must remain functional.

For regions where opt-in consent is not legally required for a particular technology, still provide accurate disclosure and respect applicable opt-out/choice signals. Do not implement a generic banner that falsely labels all cookies essential. Test fresh browser, reject, accept, custom settings, withdrawal, reload, mobile and network calls.

### 5. Forms, notices and consent

For every form:
- Identify each field, whether required, why it is needed, where it goes, who sees it, retention, and consequences of omission.
- Put a concise just-in-time explanation beside the form and link the full privacy notice.
- Use a valid lawful basis for responding to a user-initiated enquiry; do not force a marketing consent checkbox where processing is necessary to take requested pre-contract steps or another lawful basis applies.
- Separate optional marketing/newsletter consent from service/enquiry processing; unchecked by default, specific, informed, freely given, withdrawable, and recorded with timestamp/source/version where required.
- Explain file uploads and sensitive data before collection.
- Avoid collecting sensitive or child data unless strictly necessary and specifically authorised.
- Add server-side validation, rate limiting, spam protection, safe error handling and secure transport.
- Ensure UI and API enforce the same consent and validation rules. A frontend-only checkbox is not enforcement.
- Provide accessible labels, instructions, required-state, error summaries and screen-reader announcements.

Check hidden fields, referral/UTM parameters, abandoned-form analytics, autosave/localStorage and form drafts; these are also data flows. Document when draft data is stored locally and provide clear deletion controls/expiry.

### 6. Accessibility

Target WCAG 2.2 AA unless the applicable law or contract specifies another standard. Combine automated checks (axe-core or equivalent) with manual review. Automated tools do not prove conformance.

Check:
- Meaningful images have useful contextual alt text; decorative images use empty alt; complex diagrams have equivalent text.
- Video has captions and relevant audio description/transcripts; audio has transcripts.
- Text contrast at least 4.5:1 (normal) and 3:1 (large); UI components/focus indicators and graphical objects generally 3:1 against adjacent colours.
- Every input has a programmatic label; instructions and errors are associated; required fields are identified without colour alone.
- Keyboard-only operation, logical focus order, visible focus, no keyboard traps, skip links, accessible dialogs/menus, and focus restoration.
- Semantic headings, landmarks, link/button names, table headers, list semantics and accessible names for icon-only controls.
- Zoom/reflow, touch target size, orientation, reduced motion, time limits, status messages, live regions and authentication.
- Multi-step forms expose step/progress state and announce validation and success.

Do not bulk-add filename-based alt text. Write meaningful descriptions from visual inspection and content context. Mark uncertain images for human review.

### 7. Intellectual property and third-party assets

Build an asset register for images, video, audio, fonts, icons, illustrations, templates, code snippets and embedded media:
- Asset path/URL and use.
- Creator/source/vendor.
- Licence and exact terms.
- Commercial-use and modification rights.
- Attribution requirements.
- Model/property releases where identifiable people or private venues appear.
- Proof of purchase/permission and expiry/territorial restrictions.

A file existing in the repository or being publicly accessible does not prove permission. Do not assume AI-generated assets are automatically rights-cleared. Check font licences in bundled licence files and vendor terms. Flag unknown provenance; do not remove or replace without owner approval unless clearly unauthorised and replacement is approved.

### 8. Claims, reviews, pricing and endorsements

Create a claim register for every material objective or comparative claim:
- Exact wording and page.
- Claim type (quantified result, ranking, “best”, testimonial, price, guarantee, availability, certification, performance, safety, customer logo).
- Evidence required and evidence owner.
- Evidence date, sample/methodology, scope and limitations.
- Status: substantiated / partially substantiated / unsubstantiated / expired / owner confirmation required.
- Recommended safe wording.

Verify testimonials are genuine, attributable, current and authorised; disclose incentives or material relationships where required. Verify review aggregation and ratings. Ensure “best”, “leading”, “number one”, “guaranteed”, “secure”, “fully offline”, “instant”, “proven” and similar claims are supported and not misleading. Verify prices include taxes, fees, transport, scope, validity and conditions. Never fabricate evidence or convert a business-supplied number into an independently verified fact.

### 9. Ecommerce, service contracts and consumer disclosures

Where money, bookings, deposits, rentals, subscriptions or paid services are offered, inspect:
- Legal seller identity, legal status/registration where required, physical/service address, phone/email and service-of-process address where applicable.
- Clear description, full price/currency/taxes/fees, payment methods, delivery/performance timeframe, minimum term/renewal and checkout review/correction.
- Terms accessible before purchase and recordable by the customer.
- Cancellation, postponement, rescheduling, refund, return/exchange, deposit treatment, chargebacks and complaint/dispute process.
- Automatic renewals, trial conversion, late fees, failed payments and cancellation path.
- Service-specific contract, scope, exclusions, change orders, vendor responsibilities, force majeure, client dependencies, intellectual property, photography/filming permissions, liability and insurance.
- Payment security and processor responsibilities. Never store raw card data unless a compliant payment architecture explicitly requires it.

Do not invent refund windows or non-refundable-deposit clauses. Flag missing policy as a launch blocker where applicable and require business/legal approval.

### 10. Security and operational readiness

Review secrets exposure, environment variables, authentication/authorisation, RLS/database policies, API validation, rate limits, CSRF/CORS, injection/XSS, file upload handling, logging of PII, backups, access review, breach response, dependency vulnerabilities, security headers and HTTPS. Treat security review as separate from legal compliance.

### 11. Fix and verify

Prioritise:
- P0: likely unlawful/high-impact data exposure, unconsented sensitive tracking where prior consent required, exposed secrets, broken access controls, materially deceptive claims, unsafe payment or child-data handling.
- P1: missing/contradictory privacy disclosures, forms without required notices/consent, absent required seller/refund details, serious accessibility barriers, unlicensed assets in prominent use.
- P2: incomplete rights/retention workflow, non-critical accessibility defects, weak claim evidence, usability and documentation gaps.
- P3: editorial and low-risk improvements.

For each issue state evidence, impact, jurisdiction, recommended fix, whether it can be safely automated, owner dependency and verification test.

Implement only fixes supported by evidence. Do not silently alter commercial policy, legal positions, pricing, refund promises, brand claims, consent purpose, data retention or vendor configuration. Where missing facts prevent a safe fix, add an explicit owner decision and a safe temporary fallback (e.g. disable non-essential tracking, omit an unverified claim, or disable checkout) only with user approval if it changes production behaviour.

Run typecheck, lint, unit/integration tests, build, accessibility scans and relevant browser tests. Re-test all consent states, form submissions, API enforcement, keyboard paths, mobile and production preview. Report test commands and exact results; never claim tests passed if they were not run.

### 12. Deliverables

Produce:
1. Executive summary and launch recommendation: GO / CONDITIONAL GO / NO-GO, with rationale.
2. Scope, jurisdictions and assumptions.
3. Data-flow inventory and cookie/storage/SDK inventory.
4. Findings register with severity, evidence, code location, legal/technical basis, fix and verification status.
5. Asset/IP register and unresolved provenance.
6. Marketing claim evidence register.
7. Accessibility results (automated + manual limitations).
8. Changes made, files changed, tests run and test output.
9. Owner decisions / facts required.
10. Lawyer question list by jurisdiction.
11. Pull request link and explicit statement that production was not deployed or merged.

## Jurisdiction notes

Use current primary legislation, regulator guidance and authoritative sources for each target market. Cite the law/guidance and date checked. Do not rely on blog summaries where primary sources are available.

For Uganda, assess the Data Protection and Privacy Act, 2019 and Data Protection and Privacy Regulations, 2021, including registration obligations, lawful processing/consent and statutory exceptions, notices at collection, data-subject rights, retention, security, breach reporting and transfers outside Uganda. Confirm current PDPO registration and exemption status with the regulator; do not infer exemption. Assess the Electronic Transactions Act, 2011 and applicable consumer-protection/e-commerce requirements for online offers, seller identity, contact details, price, terms, delivery and refund information. Confirm applicability with Ugandan counsel.

For EU/EEA and UK visitors, assess GDPR/UK GDPR and ePrivacy/PECR rules separately, including territorial scope, controller/processor obligations, international transfers, cookie/device access rules, direct marketing, consumer cancellation rights and accessibility rules. Do not equate GDPR lawful basis with cookie consent requirements.

For US visitors, assess applicable state privacy laws, sectoral laws, FTC advertising/endorsement rules, email/SMS marketing rules, auto-renewal and consumer protection, and accessibility exposure. Do not assume one federal privacy law covers all states.

## Lawyer handoff questions

Ask counsel to confirm:
- Which jurisdictions apply based on entity, service delivery, targeting and monitoring?
- Correct legal entity/controller identity, registration/licensing and required disclosures?
- PDPO/other regulator registration and DPO obligations?
- Lawful basis and conditions for each processing purpose, including guest lists, analytics, marketing, children and sensitive data?
- Processor agreements, joint-controller arrangements, cross-border transfer safeguards and data residency?
- Required privacy notices, consent wording, cookie banner and preference-record standards?
- Retention schedule, data-subject request process and breach notification timelines?
- Consumer disclosures, cancellation/refund rights, deposit treatment and unfair contract terms?
- Enforceability of limitations, indemnities, force majeure and dispute-resolution clauses?
- Accessibility obligations and required standard?
- Copyright/trademark, image releases, testimonial permissions and AI-generated asset rights?
- Advertising substantiation, comparative claims, pricing and endorsements?
- Sector-specific requirements, insurance and recordkeeping?

## Reporting discipline

Use plain language. Distinguish law from best practice and technical risk. Cite every legal conclusion to a current authoritative source. Give confidence levels. Say "not verified" when evidence is unavailable. The result is a risk-reduction audit, not a legal certification.
