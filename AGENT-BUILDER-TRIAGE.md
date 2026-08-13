# Agent Builder MD Files & Skills — Internet Triage

A ranked survey of the best agent-builder markdown resources on the internet: SKILL.md
libraries, subagent `.md` collections, instruction-file standards (AGENTS.md / CLAUDE.md),
and the guides that teach how to write them. Compiled 2026-08-13 from four parallel
research sweeps (official Anthropic sources, community skill collections, subagent
collections, standards & guides). Star counts and repo stats were pulled live from the
GitHub API on the compile date; top repos were shallow-cloned and measured (agent counts,
frontmatter conventions, prompt-length distributions) rather than taken on faith.

---

## TL;DR — the top 10

| # | Resource | What it is | Why it made the cut |
|---|----------|------------|---------------------|
| 1 | [anthropics/skills](https://github.com/anthropics/skills) (~169k★) | Official SKILL.md corpus + spec + template + plugin marketplace | The canonical examples. `skill-creator` is the meta-skill to copy; docx/pdf/pptx/xlsx are the reference for the "instructions + deterministic scripts" pattern |
| 2 | [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) | Anthropic's official authoring playbook | Densest concrete guidance anywhere: degrees-of-freedom framework, <500-line rule, evals-before-docs, full pre-ship checklist |
| 3 | [obra/superpowers](https://github.com/obra/superpowers) (~272k★) | Community-flagship skill library (full SDLC methodology) | `writing-skills`, `brainstorming`, `test-driven-development`, `systematic-debugging` are the most-copied process skills in the ecosystem |
| 4 | [wshobson/agents](https://github.com/wshobson/agents) (~39k★) | 204 subagent .md files across 91 plugins | The reference subagent collection: real content (median 156 lines), deliberate 4-tier model assignment, "Use PROACTIVELY for…" trigger descriptions |
| 5 | [mattpocock/skills](https://github.com/mattpocock/skills) (~216k★) | "Skills for Real Engineers" | Dominates the skills.sh leaderboard; the `grill-me` adversarial-interrogation and `handoff` context-transfer patterns are original and worth stealing |
| 6 | [humanlayer/12-factor-agents](https://github.com/humanlayer/12-factor-agents) (~25k★) | Principles document for production agents | The de-facto community standard for agent design: own your prompts, own your context window, small focused agents, human contact as a tool call |
| 7 | [AGENTS.md](https://agents.md/) + [repo](https://github.com/openai/agents.md) (~24k★) | The open repo-instruction-file standard (now Linux Foundation) | 60k+ repos, 20+ tools read it natively; nearest-file-wins hierarchy; bridge into Claude Code via a one-line `@AGENTS.md` import |
| 8 | [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) | Anthropic's agent-architecture essay | Still the industry's reference taxonomy: five workflow patterns vs. autonomous agents; "simplest thing first" |
| 9 | [contains-studio/agents](https://github.com/contains-studio/agents) (~12k★, frozen) | 37 department-organized subagents | Best delegation-triggering trick in the ecosystem: `<example>`/`<commentary>` transcripts embedded in frontmatter descriptions. Copy the files; repo is unmaintained |
| 10 | [skills.sh](https://www.skills.sh) (Vercel) | "npm for agent skills" directory + install-telemetry leaderboard | The only popularity signal based on real installs rather than stars; pair with `npx skills` CLI |

---

## How this was triaged

- **In:** actively maintained (or frozen-but-excellent), real content on inspection (not
  template dumps), authoritative provenance or measurable adoption, patterns transferable
  to building our own agent library.
- **Out:** archived/stale repos, bulk-generated skill/agent dumps, name-squatting
  awesome-list clones, vendor promo dressed as curation, crawler "marketplaces" with zero
  vetting. The full reject list is at the bottom.

---

## 1. Canonical specs & official sources (start here)

### anthropics/skills — https://github.com/anthropics/skills
~169k★, active. 17 skills + the Agent Skills spec (`/spec`) + a starter template +
installable plugin marketplace. Best-in-class examples:

- **`skill-creator`** — the meta-skill. Full lifecycle: capture intent → interview →
  write SKILL.md (<~500 lines, progressive disclosure) → parallel with-skill vs baseline
  eval runs → iterate → optimize the description via trigger-accuracy evals → package.
- **`docx` / `pdf` / `pptx` / `xlsx`** — canonical "instructions + deterministic scripts"
  architecture (unpack → edit XML → validate → repack loops). Source-available, not OSS.
- **`mcp-builder`**, **`web-artifacts-builder`** — skills that teach Claude to build other
  agent infrastructure; the closest analogues to an agent-builder skill.

### The SKILL.md spec & authoring docs
- **Overview/spec:** https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview —
  required frontmatter (`name` ≤64 chars, lowercase/hyphens, no "anthropic"/"claude";
  `description` ≤1024 chars, must say *what it does AND when to use it*); progressive
  disclosure in 3 levels (~100-token metadata always loaded → <5k-token body on trigger →
  unbounded bundled files/scripts loaded only as needed).
- **Best practices:** https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices —
  the single best document to mine. Key frameworks: "the context window is a public good";
  **degrees of freedom** (high = heuristic prose, medium = pseudocode, low = exact
  do-not-modify scripts, matched to task fragility); descriptions in third person with
  trigger keywords; references one level deep with TOCs; validator feedback loops;
  **evals before docs** (3+ scenarios, baseline without the skill, test across models);
  closing pre-ship checklist that works as a CI/review gate.
- **Claude Code skills reference:** https://code.claude.com/docs/en/skills — the full
  frontmatter superset (`context: fork`, `allowed-tools`, `disable-model-invocation`,
  hooks, `$ARGUMENTS`, dynamic `` !`command` `` context). Portability note: claude.ai
  uploads and the Skills API accept only `name, description, license, compatibility,
  metadata, allowed-tools` — stay in that subset unless deliberately Claude-Code-only.
- **Open standard:** https://agentskills.io — the SKILL.md format as a vendor-neutral
  spec, adopted by Cursor, Gemini CLI, Copilot/VS Code, Codex, Goose, Amp, Letta and
  dozens more. Writing to the standard makes a skill library portable across essentially
  every major coding agent.

### Subagent format (`.claude/agents/*.md`)
https://code.claude.com/docs/en/sub-agents — YAML frontmatter + body-as-system-prompt.
Required `name` + `description` (the delegation trigger); optional `tools`, `model`
(alias or `inherit`), `permissionMode`, `maxTurns`, **`skills`** (preloads full skill
content into the subagent — the official bridge between a skill library and specialist
agents), `memory`, `isolation: worktree`, and more.

### Engineering essays
- **Building Effective Agents** (Dec 2024) — workflows (prompt chaining, routing,
  parallelization, orchestrator-workers, evaluator-optimizer) vs agents; simplicity
  first; treat tool docs as carefully as prompts.
  https://www.anthropic.com/engineering/building-effective-agents
- **Effective Context Engineering for AI Agents** (Sept 2025) — "smallest set of
  high-signal tokens"; just-in-time retrieval over pre-loading; system prompts at the
  right altitude. https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- **Equipping agents for the real world with Agent Skills** (Oct 2025) — the design
  rationale: skills as onboarding guides; metadata = table of contents, SKILL.md =
  chapters, bundled files = appendices; skills and MCP are complements, not rivals.
  https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- **Claude Code best practices** — https://code.claude.com/docs/en/best-practices —
  CLAUDE.md litmus test per line ("would removing this cause mistakes?"); advisory
  instructions vs deterministic hooks; facts in CLAUDE.md, procedures in skills.

---

## 2. Skill collections worth using

### Tier 1
- **obra/superpowers** (~272k★, in the official plugin marketplace) — full SDLC
  methodology: brainstorm → plan → subagent-driven dev → TDD → review → verify. Steal:
  `writing-skills` (the most-copied skill-authoring methodology doc), `brainstorming`
  (Socratic one-question-at-a-time), `systematic-debugging` (4-phase root-cause),
  `verification-before-completion`, `dispatching-parallel-agents`. Note:
  `obra/superpowers-skills` is **archived** — everything lives in the main repo.
- **mattpocock/skills** (~216k★) — terse, opinionated, single-author quality. Steal:
  `grill-me` (~849k installs — the agent adversarially interrogates your plan before
  executing, inverting sycophancy) and `handoff` (session-to-session context transfer).
- **vercel-labs/agent-skills** (~30k★) — gold standard for vendor-authored framework
  skills (`vercel-react-best-practices`, ~630k installs).

### Domain packs (real, active, situational)
- **K-Dense-AI/scientific-agent-skills** (~33k★) — 158 science skills + 100+ database
  integrations; best-in-class scientific domain pack.
- **coreyhaines31/marketingskills** (~44k★) — marketing/CRO/SEO/copywriting; the standard
  non-engineering pack.
- **Imbad0202/academic-research-skills** (~42k★) — research → write → review → revise.
- **OthmanAdi/planning-with-files** (~26k★) — Manus-style crash-proof file-based
  planning; steal the plan-persistence and session-recovery pattern.
- **Nutlope/hallmark** (~25k★) — anti-AI-slop design skill.

---

## 3. Subagent .md collections

### Tier 1
- **wshobson/agents** (~39k★, active) — 204 agents / 175 skills / 109 commands / 16
  orchestrators, organized as a plugin marketplace so users install 5 agents, not 200.
  Measured conventions worth copying: model tiering on every agent (71 sonnet / 55 opus /
  53 inherit / 25 haiku — haiku for mechanical work, opus for architecture/security);
  `tools:` restriction only where it earns its keep (16/204 — read-only reviewers get
  `Read, Grep, Glob`); 154/204 descriptions end with an explicit **"Use PROACTIVELY
  for X, Y, Z"** trigger clause.
- **contains-studio/agents** (~12k★, frozen since 2025-07) — 37 agents organized by
  *department* (engineering, design, marketing, product, ops). The killer pattern:
  32/37 descriptions embed 3–4 full `<example>` + `<commentary>` transcripts in the
  frontmatter, which dramatically improves auto-delegation accuracy. Also proof that
  subagents aren't only for code. Copy the files; expect no maintenance.

### Tier 2
- **VoltAgent/awesome-claude-code-subagents** (~24k★, active) — 168 agents in 10
  numbered categories. Mixed quality: real domain checklists, but 117/168 share the same
  "Query context manager" boilerplate skeleton. Use as raw material to trim, not to run
  verbatim. Worth copying: numbered category taxonomy, selective `install-agents.sh`.
- **davepoon/claude-code-subagents-collection** (~3.3k★) — 117 agents + the
  buildwithclaude.com search UI; value is the browse/marketplace packaging, not the prompts.

### Orchestration frameworks (study, don't adopt wholesale)
- **bmad-code-org/BMAD-METHOD** (~52k★, very active) — agile persona pipeline (Analyst →
  PM → Architect → Dev → QA). Steal: planning artifacts produced by one agent become
  **sharded context files consumed by the next** — the working answer to context loss
  between agents; and persona/checklist/template separation keeps agent files small.
- **ruvnet/claude-flow** ("Ruflo", ~68k★) — swarm/hive-mind orchestration. Hype-forward;
  star count outpaces verifiable substance. Worth studying the agent-topology vocabulary
  (hierarchical/mesh, queen/worker); do not treat as a source of clean agent prompts.

---

## 4. Awesome-lists & discovery

| Rank | List | Verdict |
|------|------|---------|
| 1 | [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) (~72k★) | Biggest and most active of the name-collision cluster. Well organized, 10 categories. **Skip the "App Automation via Composio" block — vendor promo, not curation** |
| 2 | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) (~30k★) | Best index of *official/company* skill collections (Anthropic, Google, Vercel, Cloudflare, Stripe, Microsoft, Trail of Bits…); explicitly filters mass-AI-generated dumps |
| 3 | [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) (~52k★) | The general Claude Code ecosystem map (skills + agents + hooks + tooling). Entry point for discovery; cross-check before adopting (submission firehose) |
| 4 | [BehiSecc/awesome-claude-skills](https://github.com/BehiSecc/awesome-claude-skills) (~10k★) | Decent secondary source, strongest on security/web-testing skills |
| 5 | [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) (~15k★) | Good hand-picked "getting started" reading list; small and slowing down |

**Directories/marketplaces:** [skills.sh](https://www.skills.sh) (Vercel — install-telemetry
leaderboard, the best real-usage signal; primary reference) · claudeskills.info (decent
editorial layer) · skillsclaude.org (five-level trust ladder — right idea) ·
augmentclaude.com (~800 genuinely hand-picked) · **skillsmp.com — crawler with zero
vetting; discovery only, vet everything.**

---

## 5. Instruction-file standards & agent-building guides

### AGENTS.md — the repo-instruction standard
- **https://agents.md/** + https://github.com/openai/agents.md (~24k★). Plain markdown,
  no schema; donated to the Linux Foundation (Dec 2025) so now vendor-neutral. 60k+ repos;
  read natively by Codex, Cursor, Copilot, Amp, Gemini CLI, Windsurf, Devin, Zed, Warp,
  Aider and more. Monorepos: nested files, **nearest file to the edited code wins**.
  Claude Code: bridge with a one-line `CLAUDE.md` containing `@AGENTS.md` — costs nothing
  and works regardless of native-support status.
- **Best practitioner guide:** [AGENTS.md Field Guide 2026](https://www.iuriio.com/blog/posts/2026/05/agents-md-field-guide-2026) —
  target 150–200 lines; imperative, command-first, with closure criteria ("Done means:
  typecheck passes, tests green"); **three-tier boundaries** (always-do / ask-first /
  never-do) plus when-then escalation rules; critical rules belong in CI/hooks, not prose.

### CLAUDE.md guides
- **[HumanLayer — Writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md)** —
  the instruction-budget argument: frontier models reliably follow ~150–200 instructions
  total, and the harness's own system prompt already spends a chunk. Every rule spends
  finite adherence budget. Progressive disclosure via `agent_docs/` + `file:line` refs
  (embedded snippets rot). Their own CLAUDE.md is <60 lines.
- Anthropic's official guidance (best-practices doc above): facts in CLAUDE.md,
  procedures in skills; per-line litmus test; `.claude/rules/*.md` with `paths:` globs as
  the middle tier between always-on memory and on-demand skills.

### Production-agent principle documents
- **[humanlayer/12-factor-agents](https://github.com/humanlayer/12-factor-agents)** (~25k★) —
  the heaviest-cited non-vendor source. Most transferable factors: #2 own your prompts
  (versioned, eval-able, not framework-assembled), #3 own your context window, #4 tools
  are just structured outputs, #7 contact humans with tool calls, #10 small focused
  agents (3–10 steps).
- **[OpenAI — A Practical Guide to Building Agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf)** —
  start single-agent; split only when prompts/tools genuinely conflict (tool *overlap*,
  not tool count, is the failure mode); layered guardrails; derive agent instructions
  from existing SOPs.
- **Google Kaggle whitepapers** ([Agents](https://www.kaggle.com/whitepaper-agents),
  [Agents Companion](https://www.kaggle.com/whitepaper-agent-companion)) — conceptual
  rather than actionable, but the AgentOps/trajectory-evaluation discipline is worth
  adopting.
- **[Simon Willison](https://simonwillison.net/tags/skills/)** — the **lethal trifecta**
  security audit (private data + untrusted content + exfiltration channel: never combine
  all three); "skills are maybe a bigger deal than MCP"; markdown + scripts beats
  protocol servers for distributing know-how.

---

## 6. Tooling for creating & validating skills

- **`npx skills`** ([vercel-labs/skills](https://github.com/vercel-labs/skills), ~29k★) —
  the de-facto package manager: `find`, `add`, `check`, `init`; works across 17+ agents.
- **anthropics/skills `skill-creator` + `/template` + `/spec`** — official scaffold;
  start here for format correctness.
- **obra/superpowers `writing-skills`** — the best authoring methodology doc.
- **[Swival/skillscheck](https://github.com/Swival/skillscheck)** — most complete
  SKILL.md linter: frontmatter, naming, description quality, secret leaks, broken links,
  token budgets, per-agent compatibility.
- **[swarmclawai/agent-skills-lint](https://github.com/swarmclawai/agent-skills-lint)** —
  cross-agent validator + collision-aware installer.
- **benchflow-ai/skillsbench** — CI quality gates + skill benchmarking harness; the
  eval-driven-development complement.

---

## 7. Triaged OUT

| Resource | Reason |
|----------|--------|
| obra/superpowers-skills | Archived — use obra/superpowers |
| iannuttall/claude-agents | GitHub-archived, 7 agents, dead |
| 0xfurai/claude-code-subagents | 138 template-generated agents, all pinned to a dated model snapshot ID (anti-pattern); stale |
| dl-ezo, lst97, stretchcloud, zhsama subagent repos | Thin, stale, or single-day aggregations (lst97's MCP-tools-in-frontmatter idea is worth noting before discarding) |
| vijaythecoder/awesome-claude-agents | Interesting orchestrator-routing idea, ~9 months unmaintained |
| karanb192 / GetBindu / JayZeeDesign / fleurytian awesome-lists | Sub-500★ name-squatting clones, SEO-flavored |
| Composio list's "App Automation" section | Vendor promo inside an otherwise good list |
| skillsmp.com as a quality source | Pure crawler, zero verification — discovery only |
| mukul975/Anthropic-Cybersecurity-Skills | Name-squats "Anthropic"; 817 bulk-generated-feeling skills |
| ruvnet/claude-flow as a prompt source | Hype outpaces substance; study topology vocabulary only |
| Medium "X00k stars!" hype posts | Numbers move fast; trust the API figures |

---

## 8. Cross-cutting patterns to steal (synthesis)

Where all four research streams independently converged — the safest defaults for
building our own agent-builder library:

1. **The description is the API.** Skill descriptions and subagent descriptions are
   routing prompts, not documentation: third person, *what + when*, trigger keywords,
   ≤1024 chars. The two proven styles are wshobson's "…Use PROACTIVELY for A, B, C"
   clause and contains-studio's embedded `<example>`/`<commentary>` transcripts.
   skill-creator treats trigger accuracy as a *testable metric* — descriptions get evals.
2. **Three-tier token discipline.** ~100-token metadata always loaded → <5k-token
   (<500-line) body on trigger → unbounded referenced files one level deep with TOCs.
   Prefer bundled scripts over generated code: deterministic, and only output enters
   context.
3. **Evals before docs.** 3+ scenarios and a baseline run *before* writing the skill
   body; iterate by watching a fresh instance use the draft; test across model tiers.
   Turn the official pre-ship checklist into a CI/review gate (skillscheck + skillsbench).
4. **Placement hierarchy.** CLAUDE.md = always-loaded *facts* (<200 lines, per-line
   litmus test); `.claude/rules/` + `paths:` = conditional facts; **skills = on-demand
   procedures**; subagents = isolated contexts (compose via the `skills:` preload field);
   plugins = the distribution wrapper. Advisory prose for preferences; hooks/CI for
   anything that must happen every time.
5. **Instruction budget is real.** ~150–200 reliably-followed instructions total,
   shared with the harness's own system prompt. Imperative, command-first, closure
   criteria ("done means…"), no vague qualifiers.
6. **Model tiering by alias, never dated snapshot IDs.** haiku for mechanical work,
   sonnet default, opus for architecture/security, `inherit` for pipeline agents.
   Restrict `tools:` only where it earns its keep (read-only reviewers, MCP-bound agents).
7. **Simplest architecture first.** Workflow patterns (chaining, routing,
   parallelization, orchestrator-workers, evaluator-optimizer) before autonomous loops;
   single agent before multi-agent; split on prompt/tool *conflict*, not ambition.
   Small focused agents, 3–10 steps, human contact as a structured tool call.
8. **Context handoff is the unsolved bit in flat collections.** The working answers:
   BMAD's artifact-sharding (one agent's planning doc becomes the next agent's context)
   and explicit handoff skills (mattpocock's `handoff`, planning-with-files).
9. **Stay portable.** Write to the open Agent Skills standard's field subset and the
   AGENTS.md convention (bridged into CLAUDE.md via `@AGENTS.md`) so the library works
   across Claude Code, Cursor, Codex, Copilot, Gemini CLI and the rest.
10. **Security triage.** Treat third-party skills like installing software; audit against
    the lethal trifecta (private data + untrusted content + exfiltration channel);
    distribution moving to marketplaces makes provenance checks part of the workflow.
