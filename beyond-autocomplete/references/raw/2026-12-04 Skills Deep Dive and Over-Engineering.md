---
tags:
  - ai
  - dev
---
## Deep dive: skill packs, and the line between over-engineering and under-using agents

Companion to [[2026-11-22 203806 Agentic Engineering Workshop]] and [[2026-12-04 Agentic Engineering Workshop Exercises]].

Placement: skills as a concept on **D2**, the Pocock flow as the **D3** lab, the over-engineering line on **D4** next to MAST and the multi-agent tax.

---

### 1. The two packs at a glance

| | mattpocock/skills | t128n/skills |
|---|---|---|
| Size | 27 skills, Engineering + Productivity | 59 skills, a curated pack |
| Origin | Matt Pocock (AI Hero) | Many from mattpocock/skills at pinned commits, plus vercel-labs, anthropics/skills and its own |
| Key idea | User-invoked (you type `/grill-me`) vs model-invoked (the agent picks it up when the task fits). A user-invoked skill may call model-invoked skills, never another user-invoked one | Pocock's engineering flow plus memory (`dream`), cleanup (`rmslop`), test-strategy choice (`engineering-principles`), writing (`write-*`), issue shaping (`to-issue`), prompt audit (`review-prompts`) |
| Install | Claude Code plugin, Codex/Copilot marketplaces, or `npx skills@latest add mattpocock/skills`. Install **one** copy per agent, otherwise every skill loads twice | `npx skills add https://t128n.github.io/skills/ -g` |
| Setup | `/setup-matt-pocock-skills` once per repo (tracker, triage labels, docs location) | Same, plus `setup-dream` per repo and `setup-daily` / `setup-writing-style` per user |

Sources: https://github.com/mattpocock/skills, https://t128n.github.io/skills/

**Pocock's stated philosophy** (useful as a D2 slide): control over process (contrasted with GSD, BMAD and Spec-Kit, which own the process); small, composable, model-agnostic, meant to be modified; align before building; a shared glossary makes agents cheaper and more consistent; feedback loops (types, browser, tests); design every day; small steps.

### 2. The flow: which skill when

| Situation | Skill | Agenda day |
|---|---|---|
| New repo | `setup-matt-pocock-skills` (+ `setup-dream`) | D2 |
| Not sure which skill | `ask-matt` | any |
| Any change, before code | `grill-with-docs` (code) / `grill-me` (non-code) → updates `GLOSSARY.md` and ADRs | D3 |
| Terms drifting | `domain-modeling` | D2–D3 |
| Agreement reached | `to-spec` → `to-tickets` (tracer bullets with blocking edges) | D3 |
| Work too big for one session | `wayfinder` (decision tickets, resolved one at a time) | D3 |
| Unsure what the UI or state model should be | `prototype` (throwaway) | D3 |
| Build one ticket set | `implement` (uses `tdd`, closes with `code-review`) | D3 |
| Build a whole spec | `implement-spec` (parallel implementer subagents on one integration branch) | D4 |
| Choosing BDD, property-based or contract tests | `engineering-principles` (t128n; skips trivial edits) | D3 |
| Hard bug or regression | `diagnosing-bugs` (reproduce → minimise → hypothesise → instrument → fix → regression-test) | D3 |
| Review | `code-review` (Standards and Spec in separate subagents, so they don't contaminate each other) | D4 |
| AI patterns in the diff | `rmslop` (t128n; only when asked) | D4 |
| PR | `pr` (summary visual, before/after evidence, one-way vs two-way door) | D4 |
| End of session | `retro` (fix the environment, most severe first); `handoff` to continue elsewhere | D5 |
| Every few days | `improve-codebase-architecture` (survey for deep modules, not a rescue tool) | D4 |
| Across sessions | `dream` (transcripts → verified wiki) | D5 |
| Human-only steps | `wizard` (credentials, dashboards, cutovers) | D4 |

**When not to reach for a skill**
- Trivial edits: a one-line fix doesn't need grilling, a spec and tickets. Scale the ceremony to the risk.
- Untested skills: test each one before installing it; most public SWE skills had no measurable effect and some hurt (SWE-Skills-Bench, https://arxiv.org/abs/2603.15401).
- Skills that fight the task: a skill with a rigid template can override the task's explicit instructions. If you see that, cut the skill down or drop it.

### 3. AI-assisted vs agentic, seen through the skills

| | AI-assisted | Agentic |
|---|---|---|
| Where the human sits | In the loop: prompt, read every output, paste, repeat | On the loop: design the specs, checks and feedback that steer the agent |
| What you produce | Code | The environment that produces code: glossary, ADRs, specs, tickets, tests, checks, skills |
| What happens after a mistake | Re-prompt | Fix the environment (`retro`): a check, a context line, a skill |
| Unit of work | A prompt | A ticket with acceptance criteria, verified by tests |
| Memory | The chat | Repo docs, handoffs, a wiki (`dream`) |

The skills map onto the workshop's artifact ladder:
- **Context** (D2): `setup-*`, `domain-modeling`, `writing-for-agents`, `review-prompts`
- **Verification** (D3): `grill-*`, `to-spec`, `to-tickets`, `tdd`, `diagnosing-bugs`, `engineering-principles`
- **Orchestration** (D4): `implement-spec`, `code-review`, `triage`, `chief-of-staff`, `software-factory`
- **Memory** (D5): `retro`, `handoff`, `dream`

### 4. The thin line: over-engineering vs under-using

**The evidence**
- Multi-agent pays off for broad, parallel, read-heavy work, at a steep token price. Anthropic's research system beat a single agent by 90.2% on its internal eval, at roughly 15× the tokens of a chat. Anthropic itself notes that most coding tasks involve fewer truly parallelizable tasks than research, and that agents are not yet good at coordinating in real time. https://www.anthropic.com/engineering/multi-agent-research-system
- Cognition, "Don't Build Multi-Agents" (June 2025): decisions get too dispersed and context can't be shared well enough between agents. The April 2026 follow-up: a narrower class works, where agents contribute intelligence while writes stay single-threaded. https://cognition.ai/blog/dont-build-multi-agents, https://cognition.ai/blog/multi-agents-working
- MAST: most multi-agent failures are spec, misalignment between agents, and verification; gains over a single agent are often minimal. https://arxiv.org/abs/2503.13657
- Gas Town (Yegge's Mayor/Polecats/Witness/Refinery town): thousands of dollars a month in API costs; by Yegge's own account it ended up building only itself and broke down with a model update. https://simonwillison.net/2026/Aug/4/steve-yegge/
- BMAD-style persona teams: 6–7 personas with handoffs, and every requirement change means re-sharding the documents. https://asantos2000.github.io/blog/post-3/

**The rule for the slide:** *start with one agent and measure cost per finished task. Add an agent only when it beats that number.*

**The agent-count ladder** (climb one rung at a time, only on evidence):
1. One agent, good context, tests it can run
2. \+ read-only subagents for exploration or research that return short summaries
3. \+ a separate reviewer with a clean context
4. \+ parallel implementers on truly independent tickets, merged on one integration branch, one owner for writes
5. \+ scheduled read-only jobs (triage, checks, ratchets)
6. Persona teams and agents coordinating agents: rarely worth it for coding

**Signs you are over-engineering**
- Personas that mainly pass documents to each other (PM → architect → dev → QA)
- An agent whose job is coordinating other agents
- More tokens spent on messages and handoffs than on code and tests
- Several agents writing to the same code at once
- The system spends its time on itself (Gas Town)
- Nobody has run the single-agent baseline

**Signs you are under-using agents**
- Still copy-pasting between chat and editor
- No tests or checks the agent can run itself
- Reading every line while the agent works instead of reviewing the result
- No context files, glossary or skills, so you repeat yourself every session
- Never resetting context, so long sessions slide into the dumb zone
- One expensive model for everything, or one cheap model for everything
- Not using a subagent even for wide read-only searches

### 5. Exercises

- **Skill safari (D2, 45 min).** Each team gets 4 skills (from both packs). They read the SKILL.md, predict when it triggers and what it produces, test the trigger, then present it in 3 minutes: what it's for, when *not* to use it, whether it's user- or model-invoked.
- **The flow end to end (D3 lab).** Ticket 2 through `grill-with-docs` → `to-spec` → `to-tickets` → `implement` (with `tdd`) → `code-review` → `pr`, on a Workhorse model. Observers log which step caught what.
- **Persona team vs one agent (D4, 75 min).**
	- Before: everyone predicts the cost ratio between the two runs.
	- Run A: a persona pipeline (PM, architect, developer, QA personas handing documents along).
	- Run B: one agent with the grill → spec → TDD → review flow.
	- Same ticket, same model tier. Log tokens, cost, wall time, held-out pass rate and the number of handoff messages.
	- Debrief: where did run A's tokens go? Which persona added a finding the single agent missed?
- **"Justify the agent" cards (D4, 30 min).** Scenarios such as: rename a field across 40 files; research 5 libraries; review a risky migration; build 3 independent endpoints; nightly dependency triage. Teams place each on the agent-count ladder and defend the rung. Reference answers revealed at the end.
- **Skill audit (D2, ties to the mini SkillsBench).** Teams A/B one installed skill on three tasks and decide keep, trim or drop.
