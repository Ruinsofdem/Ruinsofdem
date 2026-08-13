# Openclaw Agent Scoping — GPI NSW

**Prepared:** 13 August 2026 · Openclaw pipeline stage 2 (agent-scoper)
**Source:** clients/gpi-nsw/01-prospect-profile.md
**Client contact:** Theo Tsakonas, Managing Director

## Business profile
GPI NSW is a 26-year-old family-run commercial painting contractor in Mortdale, Sydney, serving commercial, construction, government, and industrial clients across the metro area. Small leadership team (Theo MD, Nick and James in operations, Kathy in marketing) with site crews; work arrives via builder relationships and tenders, not consumer channels. Tech stack is minimal — dated informational website, no visible CRM or job-management system; assume spreadsheets, email, and Xero/MYOB until scoping call confirms.

## Pain points identified
- Quote/tender turnaround: ITQs with plan sets arrive by email; estimating and quote formatting consume senior time, and slow quotes lose tenders
- Compliance documentation rebuilt per site — SWMS, induction packs, WHS docs, client-specific protocols
- Progress claims and variations tracked manually against strict Security of Payment Act (NSW) timing; late claims and undocumented variations leak cashflow
- Coordination buried in the inbox — builder RFQs, supplier invoices, site issues all arrive unstructured with no triage or routing
- Owner-level attention consumed by ops admin that shouldn't require the MD

## Recommended agents

### Tender & Quote Intake Agent — Priority 1
**Category:** Ops Automation (with Sales & Outreach elements)
**Why this business:** GPI's revenue engine is tender-driven — every hour cut from quote turnaround directly increases win rate, and the intake pattern (ITQ email + plan PDFs → structured estimate → formatted quote letter) is highly repeatable. The MD and estimators currently carry this manually.
**Quick win:** Yes (Impact 3, Urgency 3)
**Dependencies:** Sample of 3–5 past ITQs and matching submitted quotes; GPI's quote letter template; agreed rate/margin reference sheet
**Estimated complexity:** Medium

### Compliance Docs Agent — Priority 2
**Category:** Ops Automation
**Why this business:** Every new site requires SWMS, induction packs, and client-specific protocols that are largely reassembled by hand from prior jobs. Template-driven generation with human sign-off recovers hours per project and standardises quality across sites.
**Quick win:** Yes (Impact 3, Urgency 3)
**Dependencies:** GPI's existing SWMS/induction templates and 2–3 recent examples; list of common scopes (spray, decorative, anti-graffiti, heights, confined spaces)
**Estimated complexity:** Low–Medium

### Claims & Variations Agent — Priority 3
**Category:** Ops Automation
**Why this business:** SOPA NSW claim windows are unforgiving and variations that go undocumented are unrecoverable margin. A deadline-tracking, claim-drafting, variation-register agent converts directly to cashflow — but needs per-project contract data to exist somewhere structured first.
**Quick win:** No (Impact 3, Urgency 2, Effort 2 — depends on project data capture)
**Dependencies:** Per-project register (contract sum, claim schedule, contact) — can be a simple shared sheet established during onboarding; copy of a typical head-contract claim clause
**Estimated complexity:** Medium

### Inbox Triage Agent — deferred
**Category:** Customer-Facing / Ops Automation
**Why deferred:** High value but requires mailbox integration decisions (shared inbox vs individual), and its routing rules fall out naturally once agents 1–3 define what "actionable mail" looks like. Revisit in phase 2.

## Priority scoring
| Agent | Impact | Effort (3 = simplest) | Urgency | Score |
|---|---|---|---|---|
| Tender & Quote Intake | 3 | 2 | 3 | 8 |
| Compliance Docs | 3 | 3 | 2 | 8 |
| Claims & Variations | 3 | 2 | 2 | 7 |
| Inbox Triage | 2 | 1 | 2 | 5 (deferred) |

Tender & Quote Intake ranks first on urgency (directly revenue-linked) despite equal score with Compliance Docs.

## Build order
1. **Tender & Quote Intake Agent** — revenue-side quick win, anchors the engagement on money in
2. **Compliance Docs Agent** — lowest complexity, immediate hours saved, builds trust in AI-drafted documents with sign-off discipline
3. **Claims & Variations Agent** — highest cashflow protection, but build after the project register exists (established during agents 1–2 onboarding)

## Pre-build requirements
- Confirm actual tool stack on scoping call (assumed: spreadsheets + email + Xero/MYOB; no CRM)
- Collect: quote letter template, 3–5 past ITQ/quote pairs, SWMS + induction templates, sample head-contract claim clause, rate reference sheet
- Establish a simple per-project register (shared sheet) during onboarding — feeds agents 1 and 3
- Nominate a human approver per document type (quotes: Theo/estimator; SWMS: ops manager; claims: Theo)

## Notes for agent-builder
- **Human-in-the-loop is non-negotiable:** SWMS/WHS docs carry legal weight; progress claims have statutory force under SOPA NSW. All three agents draft — humans approve and issue. No agent sends anything externally unsupervised.
- **Deadlines are surfaced, never silently acted on:** the Claims agent must alert with dates and drafts, not submit.
- **Tone:** family business with 26-year builder relationships — client-facing drafts (quote letters, claim cover emails) should be direct, warm, tradesman-professional; no corporate filler.
- **Portals:** head contractors mandate Procore/Aconex/Hammertech — agents prepare content for humans to upload; do not assume API access.
- **Australian context:** AUD, GST, NSW WHS Regulation 2017 terminology, Security of Payment Act (NSW) 1999 claim mechanics, Australian date formats.
- **Low technical capability assumed:** agents must run on email/shared-drive workflows, not require GPI to adopt new software.
