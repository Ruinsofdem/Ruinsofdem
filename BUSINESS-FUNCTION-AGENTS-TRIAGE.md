# Business-Function Agent Skills — Internet Triage

Companion to `AGENT-BUILDER-TRIAGE.md`. That report covered the general agent-builder
ecosystem; this one triages the best agent-building md files and skills for **commercial
business departments**: Operations Management, Marketing, and Finance/Accounting.
Compiled 2026-08-13 from three parallel research sweeps, one per department, targeting
material deployable for SME clients. GitHub stats verified live where possible; top repos
were sampled/inspected rather than judged by stars alone.

---

## TL;DR — top picks per department

| Department | #1 pick | Runner-up | Best niche find |
|------------|---------|-----------|-----------------|
| **Operations / OM** | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) — official `operations`, `small-business`, `customer-support`, `human-resources`, `product-management`, `productivity` plugins (~23.5k★) | [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) business-operations suite (~24.4k★, verified hand-written) | [ericporres/email-triage-plugin](https://github.com/ericporres/email-triage-plugin) (26★) — alias-aware email routing, the best EA pattern found |
| **Marketing** | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (~44k★, practitioner-written, dominates skills.sh installs) | [aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills) (2.6k★) — 120 skills + 8 deterministic auditor gates | [thatrebeccarae/claude-marketing](https://github.com/thatrebeccarae/claude-marketing) (100★) — the closest thing to "agency deploying for SME clients" that exists |
| **Finance** | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) `finance` plugin (reconciliation, close-management, variance-analysis, invoice-chase) | [anthropics/financial-services](https://github.com/anthropics/financial-services) — Month-End Closer, GL Reconciler, Model Builder agent templates + managed-agent deploy scripts | [openaccountant/skills](https://github.com/openaccountant/skills) (52★) — 44 pure-SME bookkeeping skills with a portable CSV fallback mode |

**The single biggest find:** `anthropics/knowledge-work-plugins` — official, actively
maintained, and structured plugin-per-department (skills + slash commands + `.mcp.json`
connectors + router), explicitly designed to be forked and customized per client. It is
the natural backbone for all three departments, with community packs layered on top.

---

## 1. Operations Management (OM / Office Manager / COO-level)

### Tier 1

**anthropics/knowledge-work-plugins** (~23.5k★, official, active — the default plugin
marketplace for Claude Cowork). Each plugin = `plugin.json` + `.mcp.json` + `commands/` +
`skills/`. The relevant plugins, with named contents:

- **`operations`** — skills: `vendor-management`, `process-optimization`,
  `change-management`, `risk-assessment`, `compliance-tracking`, `resource-planning`;
  commands: `/process-doc` (flowcharts, RACI, SOPs, runbooks), `/vendor-review`,
  `/change-request`, `/capacity-plan`, `/status-report`, `/runbook`.
- **`small-business`** — the closest thing to a ready-made SME ops agent: 15 skills +
  15 commands + a natural-language router ("I'm stressed about payroll" →
  `/plan-payroll`). Standouts: `business-pulse`, `/monday-brief`, `/friday-brief`,
  `/quarterly-review`, `ticket-deflector`, `invoice-chase`, `cash-flow-snapshot`,
  `job-post-builder`, `contract-review` (DOCX redline), `smb-onboard` (client setup
  wizard). Patterns worth stealing wholesale: approval checkpoints before any external
  action; graceful degradation with partial tool connections.
- **`customer-support`** — `ticket-triage` (P1–P4 taxonomy, routing rules, duplicate
  detection), `response-drafting`, `escalation`, `knowledge-management`; `/triage`,
  `/draft-response`, `/escalate`, `/kb-article`.
- **`human-resources`** — `employee-handbook`, `recruiting-pipeline`, `org-planning`,
  `people-analytics`, `compensation-benchmarking`; `/onboarding` (checklist + first-week
  calendar + tool-access list), `/draft-offer`, `/policy-lookup`, `/performance-review`.
- **`product-management`** (doubles as project management) — `feature-spec`,
  `roadmap-management` (RICE/MoSCoW), `stakeholder-comms`, `metrics-tracking` (OKRs);
  `/write-spec`, `/stakeholder-update`, `/metrics-review`.
- **`productivity`** (EA-adjacent) — `task-management` (shared TASKS.md) and
  `memory-management` with a **two-tier memory pattern** (CLAUDE.md working memory +
  `memory/` deep storage) — excellent for persistent per-client agents. Gap: no dedicated
  meeting-notes skill; fill from claude-office-skills or Fabric.

**anthropics/skills — `internal-comms` + `doc-coauthoring`** — `internal-comms` is a
~200-word SKILL.md acting as a router to per-format example files (3P updates,
newsletter, FAQ answers, general comms). The canonical pattern for "company voice"
customization: swapping example files per SME client.

**alirezarezvani/claude-skills** (~24.4k★, 362 skills, active, MIT). Sampled and verified
hand-written expert content (weighted vendor scorecards with KEEP/REVIEW/REPLACE
verdicts, anti-patterns grounded in real incidents, forcing-question libraries — not
bulk generation). Best ops skills: `process-mapper` (BPMN, bottleneck analysis),
`vendor-management`, `capacity-planner` (Erlang-C staffing), `knowledge-ops` (SOP/runbook
quality management), `procurement-optimizer` (SaaS spend consolidation), plus a
6-skill PM suite (Jira/Confluence via Atlassian MCP) and an 11-skill productivity/GTD set.
Uses `context: fork` to isolate heavy data — a pattern worth copying.

### Tier 2

- **contains-studio/agents** (~12.4k★, frozen) — subagent persona format reference.
  Named ops agents: `support-responder` (verified: 2,000+ words, per-channel templates,
  decision trees, metrics), `analytics-reporter`, `finance-tracker`,
  `legal-compliance-checker`, `studio-producer`, `project-shipper`,
  `feedback-synthesizer`, `sprint-prioritizer`. Startup-flavored — de-startup-ify for
  SMEs; copy the description-with-examples frontmatter format more than the content.
- **claude-office-skills/skills** (381★, org-maintained, 136+ skills) — the
  office-manager slice: Admin Assistant persona (email-drafter + meeting-notes),
  email classification, invoice generation/expense tracking, HR automation, contract
  review. Solid-practical rather than deeply expert; good raw material.
- **VoltAgent/awesome-claude-code-subagents** `voltagent-biz` plugin —
  `project-manager`, `scrum-master`, `business-analyst`, `customer-success-manager`,
  `technical-writer`, `legal-advisor`. Competent but templated; breadth insurance only.

### Niche gems
- **ericporres/email-triage-plugin** (26★) — alias-aware routing: map email aliases to
  default priority tiers so ~80% of mail classifies instantly, LLM judgment reserved for
  the rest; read-only + confirm-before-action.
- **nbashaw/claude-cs** (91★, from real support ops at Lex) — a *meta-skill* that
  interviews the business and generates a bespoke support-automation directory. The
  generate-a-custom-system pattern fits an agency deployment model perfectly.
- **w95/awesome-claude-corporate-skills** (154★, unmaintained snapshot) — useful
  shopping index of 166 skills by corporate role (SOP-builder, RFP-builder,
  supplier-scorecard, board-meeting-prep, QBR-builder); verify each upstream.

### Pattern sources (architecture, not content)
- **strands-agents/agent-sop** (1.1k★, AWS-backed) — markdown SOPs with **RFC-2119
  keywords (MUST/SHOULD/MAY)** and parameterized inputs; the best formalization of
  "SOP as agent instruction" found.
- **BMAD-METHOD** (~49–52k★) — persona + owned-document-type + explicit handoff
  artifacts (Analyst → brief → PM → PRD). Note their 2026 consolidation of Scrum
  Master/QA into the Developer agent: **fewer, richer agents beat many thin ones.**
- **danielmiessler/Fabric** — `transcribe_minutes`, `summarize_board_meeting`:
  battle-tested one-shot patterns to embed inside meeting-notes skills.

---

## 2. Marketing Department

### Tier 1

**coreyhaines31/marketingskills** (~44k★, active, MIT, by Corey Haines — a real
practitioner). ~49–60 skills, each with `references/` and `evals/` subfolders; works
across the Agent Skills standard. Dominates the skills.sh marketing leaderboard:
`seo-audit` (~186k installs), `copywriting` (~177k), `marketing-psychology`,
`content-strategy`, `programmatic-seo`, `ai-seo`, `copy-editing`; also `cro`, `emails`,
`ads`, `ab-testing`, `analytics`, `attribution`, `social`, `cold-email`, `pricing`,
`offers`. Inspected `copywriting/SKILL.md`: ~2,500 words, versioned frontmatter with
trigger phrases, concrete headline formulas and weak-vs-strong CTA tables — not slop.
**Key architecture:** `product-marketing` is the foundation skill all others read first —
it holds client/product context. Exactly the per-client-context pattern an agency needs.
Limitation: procedural knowledge only, no execution layer — pair with MCP integrations.

**aaron-he-zhu/aaron-marketing-skills** (2.6k★, very active, v19+). 120 skills across 7
disciplines (SEO/GEO, social, email, paid ads, influencer, launch, brand narrative).
Standout: **8 deterministic auditor gates** producing typed SHIP/FIX/BLOCK verdicts with
veto items (CORE-EEAT 80-item content publish gate, SEND email pre-send gate, ROAS
paid-ads scale gate…). Every skill follows one shared 7-section contract with explicit
handoff shapes. The worker never grades its own output — critical for autonomous agents
at SME clients.

**AgriciDaniel/claude-ads** (~8k★, active, Python-backed) — best paid-ads resource: 12
platforms, 250+ weighted audit checks, evidence-coverage grading (audits below 60%
evidence marked "insufficient" rather than guessed). **Best-in-class safety model:**
read-only by default; writes require tested capability + explicit IDs + before/after diff
with blast radius + owner approval + idempotency key + verification window. Same author:
`claude-blog` (5-gate blog delivery contract) and `claude-email`.

**thatrebeccarae/claude-marketing** (100★ but active, practitioner, tested in real
engagements) — the closest existing thing to "agency deploying for SME clients." 56
skills in 6 packs: DTC (Klaviyo/Shopify/GA4/Looker Studio), Paid Media, SEO/AEO, Content,
Growth/CRO, Strategy; plus client-ready HTML report/deck generation and weekly GTM diff
checks. **Three-layer file split worth copying:** `SKILL.md` (decision trees) +
`REFERENCE.md` (benchmarks, API schemas, rate limits) + `EXAMPLES.md` (worked prompts
with expected output). Best analytics/reporting coverage of any repo surveyed.

**CosmoBlk/email-marketing-bible** (261★, current) — 55k words, 19 chapters, 908 cited
sources, **19 industry-vertical playbooks** (swap the vertical per SME client); operates
Klaviyo/Mailchimp/Resend/beehiiv via MCP under "supervised autonomy" — hard pre-send
gates (GDPR/CAN-SPAM/CASL/CCPA review + human approval before any blast). Companion:
`CosmoBlk/email-design`.

### Tier 2 (sub-function specialists)

| Resource | Best for |
|----------|----------|
| [contains-studio/agents](https://github.com/contains-studio/agents) marketing dept | Format reference; `content-creator` (Content Multiplication Model: 1 pillar → 10 social pieces, quantified specs), platform agents (`tiktok-strategist`, `instagram-curator`). Unmaintained, consumer-app flavored |
| [OpenClaudia/openclaudia-skills](https://github.com/OpenClaudia/openclaudia-skills) (631★, active) | Breadth + free API execution: `semrush-research`, `google-analytics`, `hubspot`, `google-ads`, `facebook-ads`, `content-calendar` |
| [ivangfalco/ads-skills](https://github.com/ivangfalco/ads-skills) (242★) | LinkedIn/Meta/Google ads strategy + 39 API scripts, by ColdIQ's Head of Growth |
| [mathiaschu/meta-ads-analyzer](https://github.com/mathiaschu/meta-ads-analyzer) (410★) | Meta-specific diagnosis (Breakdown Effect, Learning Phase) + MCP server |
| [zubair-trabzada/ai-marketing-claude](https://github.com/zubair-trabzada/ai-marketing-claude) (2.4k★) | Client-ready PDF audit deliverables; skill depth is mid |
| [stevenflanagan1/social-ai-team](https://github.com/stevenflanagan1/social-ai-team) (188★) | End-to-end SMB social workflow: brand setup → calendar → captions → monthly review |
| [wondelai/skills](https://github.com/wondelai/skills) (1.9k★) | Strategy/positioning frameworks distilled from business books |
| alirezarezvani/claude-skills marketing domain (~48 skills) | CMO advisory, AEO, **local SEO / Google Business Profile** — rare and valuable for SME clients |

### Sub-function → source map
- **Content/copy/brand voice:** coreyhaines31 (`copywriting`, `content-strategy`,
  `product-marketing`) + aaron-he-zhu narrative gates
- **SEO/CRO:** coreyhaines31 (`seo-audit`, `programmatic-seo`, `ai-seo`, `cro`) +
  alirezarezvani local-SEO/GBP
- **Social:** stevenflanagan1 (SMB workflow) + aaron-he-zhu ECHO gate + contains-studio
  platform agents
- **Email:** email-marketing-bible + email-design + aaron-he-zhu SEND gate + Klaviyo MCP
- **Paid ads:** AgriciDaniel/claude-ads (ops + safety) + ivangfalco (strategy) +
  mathiaschu (Meta diagnosis)
- **Analytics/reporting:** thatrebeccarae (GA4/GTM/Looker + HTML client reports) +
  coreyhaines31 `analytics`/`attribution`

---

## 3. Finance / Accounting Department

### Tier 1

**anthropics/knowledge-work-plugins — `finance` plugin.** Skills: `reconciliation`,
`close-management`, `journal-entry-prep`, `financial-statements`, `variance-analysis`,
`audit-support`, `sox-testing` (trim for SMEs). Related high-install skills in the repo:
`invoice-chase` (drafts overdue-invoice reminders from QuickBooks/PayPal data),
`tax-prep`, `tax-season-organizer` (quarterly liability + 1099-NEC/W-9 gap detection).

**anthropics/financial-services** (official, Apache 2.0, file-based markdown/YAML with
lint/sync scripts). Cherry-pick the Fund Admin & Finance Ops quadrant for SMEs:
**Month-End Closer** (accruals, roll-forwards, variance commentary), **GL Reconciler**
(break detection, root-cause tracing, sign-off routing), **Statement Auditor**,
**Model Builder** (3-statement/DCF live in Excel), `/debug-model` (Excel audit: formula
tracing, hardcode detection, balance checks). Deployment gold for an agency:
`managed-agent-cookbooks/` + `deploy-managed-agent.sh` — headless production deployment
templates. Skip the capital-markets half (pitch/CIM/equity research) and the
enterprise-priced data connectors.

**anthropics/skills `xlsx`** — the foundation layer under every finance agent. Critical
pattern: **LibreOffice-based formula recalculation verifying zero formula errors before
delivery.** Bundle it under every finance agent deployed.

**anthropics/claude-cookbooks** — `02_skills_financial_applications.ipynb` (CSV → Excel →
PPT → PDF reporting pipelines — the exact shape of an SME monthly-reporting agent) and
`creating-financial-models/SKILL.md` (173 lines: DCF, sensitivity, Monte Carlo — with an
explicit **Quality Checks section** and upfront limitations block; the best finance
SKILL.md *template* found anywhere).

### Tier 2 (SME community packs — deployable with review)

- **openaccountant/skills** (52★, small but active, MIT) — best pure-SME coverage: 44
  skills including invoice aging, cash-flow forecasting, P&L, break-even, client
  profitability, runway, month-end close, payment-processor imports
  (Stripe/PayPal/Square/Wise). **Dual-mode design:** works via tool calls OR standalone
  CSV/spreadsheet instructions — the standalone mode makes them portable to any client
  stack. Caveat: 19 US-centric tax skills carry no regulated-advice disclaimers — add
  them before deployment.
- **ComposioHQ `invoice-organizer`** — #1 accounting skill by installs on skills.sh:
  reads messy invoice/receipt files, extracts, renames, sorts for tax prep — perfect SME
  AP intake pattern. Its QuickBooks/Xero automation skills **route client data through
  the third-party Rube MCP** — rewrite against official Intuit/Xero MCP servers for
  data-sensitive clients.
- **Layer-Fi/bookkeeper-skill** (5★, vendor-tied — don't deploy as-is, steal the
  patterns): **two-step change protocol** (preview + explicit approval before any ledger
  mutation), before/after financial-impact previews, idempotent bulk ops via external
  IDs, and a separate `accounts-reference.md` mapping the chart of accounts.
- **whawkinsiv/solo-founder-superpowers** (233★) — `accounting` skill plus MRR/ARR/churn
  modeling and burn-rate budgeting; well matched to micro-SME clients; solo-maintainer
  risk.
- **alirezarezvani/claude-skills finance trio** — `financial-analyst` (ratio analysis,
  DCF, forecasting; stdlib-only Python tools, local processing), `saas-metrics-coach`
  (ARR/MRR/churn/CAC/LTV/NRR), `business-investment-advisor`.

### The doctrine document
**CFO Connect: "How Anthropic's Finance Team Uses 150 Claude Skills"** — not code, but
the best finance-agent design doctrine found: two-tier skills (foundational data-schema
skills + thin workflow skills); domain experts (accountants, not IT) author the skills;
mandatory verification tabs proving debits=credits; exception flagging with source
citations; version-controlled repo distributed as workspace plugins; human review before
anything touches the ledger.

### Compliance caveats (flag to clients)
- **Tax output = regulated-advice risk.** Constrain deployed tax skills to document
  organization and computation drafting; route conclusions through the client's
  accountant; embed disclaimer language (JoelLewis/finance_skills has good wording).
- **Jurisdiction:** nearly everything surveyed is US-GAAP/IRS-centric (1099, W-9, sales
  tax nexus) — localize before deploying outside the US.
- **Third-party MCP processors** (Rube, Layer, Octagon) touch client financial data —
  prefer official vendor MCP servers or CSV-based flows.
- **Human sign-off is non-negotiable** before agent output touches a ledger or filing —
  every serious source, including Anthropic's own finance team, enforces this.

---

## 4. Triaged OUT (all departments)

| Resource | Reason |
|----------|--------|
| K-Dense scientific skills (for finance) | Science research pack; zero SME accounting value despite the "finance" label on market-data skills |
| VoltAgent subagents (for finance) | Nearest is `quant-analyst` (trading) — wrong domain |
| wshobson/agents business plugins | `quantitative-trading` is trading, not accounting; only marginal business-analytics value |
| OctagonAI/skills | Well-made but all public-market research + hard vendor API dependency |
| mysticaltech/marketingskills | Stale fork of coreyhaines31 — canonical-source confusion |
| borghei/Claude-Skills, minhnv0807/ai-business-skills | Bulk-generated megapack clones / SEO-farm characteristics |
| charlesdove977/procedure-ops ("COO-in-a-box") | Near-zero adoption, unverifiable; anthropics `operations` covers it better |
| accounting-skills.com | Repo returned 404 at check time; overstated marketing claims — verify existence before relying on it |
| Gumroad paid skill bundles | Repackaged open-source content |
| Vendor listicles (hyperfx, get-ryze, admove) & scraped mirrors (mcpmarket, tonsofskills) | Self-promotion / no added curation — discovery only, never quality judgments |
| skills.sh for ops sourcing | Leaderboard is real but dev-dominated; no operations/business category — use only for install-count checks |

---

## 5. Cross-department patterns to standardize

These recurred independently across all three sweeps — the safest defaults for building
department agents for SME clients:

1. **Plugin-per-department packaging** (knowledge-work-plugins): skills (auto-invoked) +
   slash commands (explicit triggers) + `.mcp.json` connectors swapped per client stack +
   a natural-language router. Fork and customize per client.
2. **One foundation/context skill per client** that all workflow skills read first —
   Corey's `product-marketing`, Layer-Fi's `accounts-reference.md`, a client's chart of
   accounts or brand voice file. Two-tier architecture: fat context skill, thin workflow
   skills.
3. **Separate auditor/gate skills with typed verdicts** (SHIP/FIX/BLOCK, KEEP/REVIEW/
   REPLACE) and veto items — the worker never grades its own output. Deterministic gates
   before anything ships, sends, or posts.
4. **Read-only by default; capability-gated writes** — preview + before/after diff +
   blast radius + human approval + idempotency keys for anything touching ad spend,
   email sends, or ledgers. Approval checkpoints and graceful degradation when only some
   tools are connected.
5. **Verification-first outputs**: check tabs proving debits=credits, LibreOffice formula
   recalculation on every delivered spreadsheet, evidence-coverage grading on audits
   (below-threshold = "insufficient", never guessed).
6. **Three-layer skill files**: SKILL.md decision trees + REFERENCE.md benchmarks/API
   schemas + EXAMPLES.md worked outputs; progressive-disclosure routers to per-format
   example files for client voice.
7. **Industry-vertical playbooks** (email-marketing-bible's 19 verticals) — swap the
   vertical per SME client instead of rewriting the skill.
8. **Evals folders per skill** (coreyhaines31) so agents can be regression-tested across
   clients; RFC-2119 constraint language (MUST/SHOULD/MAY) in SOP-style skills.
9. **Fewer, richer agents beat many thin ones** (BMAD's 2026 consolidation) — persona +
   owned document type + explicit handoff artifacts between agents.
10. **Standalone fallback mode**: every integration-dependent skill should also work from
    pasted data / CSV exports ("keyless Tier-1"), upgrading when APIs are connected.
