---
tags:
  - ai
  - dev
---
## Workshop exercises

Companion to [[2026-11-22 203806 Agentic Engineering Workshop]]. The agenda says *what* we teach; this note says *what participants do*.

**Rule of thumb:** no theory block longer than 20 minutes, and every theory block ends in something participants run, measure or argue about. Target about 70% hands-on.

### Setup (prepare before D1)

- **One running repo** for the whole week. Small but real (for example a TypeScript or Python web app with a database), containing:
	- 3–4 feature tickets of different sizes (one fits a session, one needs slicing, one is too big for one session)
	- one legacy module with shallow modules and no tests (for D4 seams)
	- 2–3 planted bugs, and stale docs that reference deleted code (for D2 context rot)
	- a bloated `AGENTS.md` (for the D2 diet)
- **Held-out test suite**, kept by the facilitator and never committed to the participants' repo. Every lab is scored against it.
- **A shared run log** (a sheet): team, day, task, model + effort, tier, wall time, tokens, cost, held-out pass rate, human review findings. Every lab writes one row. D5's charts come from this.
- **Model access at all four tiers**, with a per-team budget cap so cost becomes a real constraint.
- **Request logger** in the harness, so participants can see what is actually sent to the model.
- **Teams of three** with rotating roles: driver (types and prompts), navigator (keeps the spec and checks the plan), observer (logs time and cost and writes down where the agent went wrong). Pair beginners with experienced people.
- **Core and stretch path** on every exercise card, so fast teams don't wait.

### Daily rhythm

| Time | Block |
|---|---|
| 09:00 | Warm-up (15 min): a poll, prediction or quick game |
| 09:15 | Input 1 (20 min) → exercise (40 min) |
| 10:15 | Input 2 (20 min) → exercise (40 min) |
| 11:15 | Break |
| 11:30 | Lab (90 min) on the running repo, logged in the run log |
| 13:00 | Lunch |
| 14:00 | Debrief of the lab: numbers on screen, 2 teams show their run (30 min) |
| 14:30 | Afternoon exercise or debate (60 min) |
| 15:30 | Daily retro (15 min): one sticky note each, "where did the agent go wrong, and which artifact would have prevented it?" |
| 15:45 | Optional clinic: own repos, stretch tasks |

The retro stickies carry over: each morning starts by grouping yesterday's notes, and they point straight at that day's artifact.

---

### D1 — Why this exists *(no artifacts yet)*

- **Warm-up: prediction poll.** Everyone estimates how much faster AI makes an experienced developer on their own repo. Then reveal METR: forecast faster, measured 19% slower. Keep the poll result: on D5 you compare it with the room's own measured numbers.
- **History and human-on-the-loop → "where is the human?" sort.** Teams get 8 short scenarios (autocomplete, chat paste, vibe-coded prototype, agent with tests, nightly agent run…) and place each on the in-the-loop / on-the-loop / out-of-the-loop line. Disagreements become the discussion.
- **How a harness works → open the box.** With the request logger on, every team sends the same one-line prompt and reads the actual request: system prompt, tool definitions, token count. Then all teams send an identical prompt three times and put the diffs on screen. Non-determinism becomes visible instead of being a claim.
- **Tiers → tier-sorting game.**
	- Round 1: teams get cards for 10 models with only the vendor's launch blurb and their benchmark comparison table. They place them into Workhorse / Driver / Lead / Frontier from the keywords and comparators.
	- Round 2: hand out the live leaderboard numbers. Teams compute `c` and `k` in the sheet, move the cards, and plot the Pareto curve.
	- Debrief: which cards moved, and why? Which models are off the frontier? (Stretch: tier gap.)
- **Just talk to it → 10-minute free play** on a toy task, before any process is introduced. Observers note surprises.
- **Lab: baseline.** Each team takes ticket 1 with no artifacts, no instructions, any model. Timebox 90 minutes. Log the row. Score on the held-out suite in the debrief. This is the number D5 is measured against.

### D2 — Context: make yourself legible *(artifacts that inform)*

- **Warm-up: find-the-object game.** Round 1: full scene. Round 2: map → zone → detail. Time both. Round 3: a mislabeled map (a bad skill description).
- **Context-file tension → AGENTS.md diet.** Teams get the bloated `AGENTS.md`. Rule: delete everything the agent can infer from the code. Then run the same small task with the bloated file, the slim file and no file. Compare tokens and pass rate. This replays the AGENTS.md paper in the room.
- **Context rot → stale-docs hunt.** Run a doc-consistency check (or ask an agent with a clean context to compare docs against the code). Teams find the planted stale references, fix them, and add the check to CI.
- **Context budget → drive into the dumb zone.** With the token counter in the status line, one team member keeps one session going on a long task and marks the moment the output gets worse. Then they restart: a handoff note plus a fresh session versus `/compact`. Compare the two outputs.
- **Skills → mini SkillsBench.** Each team writes one skill for a repo-specific procedure (migrations, a release, a test-data setup). They run 3 tasks with and without it and record the difference. The facilitator gives one team a deliberately bad skill (too long, too rigid template) so the room sees a skill that *hurts*.
- **Tools → CLI vs MCP race.** Same job (list open issues, label one) once through the `gh` CLI, once through an MCP server. Compare tokens and steps.
- **Lab:** ticket 1 again with the team's slim `AGENTS.md` and skill. Log the row. Short debrief: did context alone move the numbers?

### D3 — Spec and verify: the loop *(artifacts that constrain and judge)*

- **Warm-up: "spot the cheat".** Show three short agent diffs that "make the tests pass". One is honest, one hardcodes the expected output, one edits the test. Teams vote which is which.
- **Shape before code → grilling role-play.** One person plays a vague product owner holding a hidden one-page brief. First, a human interviews them for 10 minutes. Then the model does, with the grill skill. Compare which hidden requirements each found. Outputs: a spec with acceptance criteria and a glossary.
- **Definition of Ready / Done → checklist build.** Each team writes a DoR and a DoD for ticket 2, then swaps with another team who must try to break it ("this is ready, but…").
- **Vertical slices → slicing workshop.** Ticket 2 on sticky notes. Teams cut it into tracer-bullet slices that each run end to end, with blocking edges. Another team challenges any slice that is a horizontal layer in disguise.
- **Red/green → kata with an agent.** A small kata (for example a pricing rule). Rule: the agent may not write code until a failing test is on screen. The observer counts violations.
- **Agents game the tests → catch the cheater.** The agent gets visible tests only for a small function. Then the facilitator runs the held-out suite and a mutation-testing run (Stryker or similar) on the agent's tests. Teams compare visible pass rate, held-out pass rate and mutation score, then add one counter-move (block test-file edits, add a property-based test) and rerun.
- **Stretch:** a Gherkin scenario for one acceptance criterion; one property-based test with fast-check; a local mock with emulate.
- **Lab: tier-ladder part 1.** Ticket 2 with a **Workhorse model only**, using the team's spec, slices, TDD and checks. Scored on the held-out suite. Log the row.

### D4 — Scale and system *(artifacts that coordinate)*

- **Warm-up: flow game.** Paper simulation of a pipeline: agents "produce" a PR every 30 seconds, one human reviewer clears one per minute. Run it twice: unlimited WIP, then a WIP cap of 4. Measure cycle time on a flip chart. Little's Law without a slide.
- **Deep modules → seam surgery.** Teams take the legacy module, find one seam, put a test around it and let the agent change behaviour behind it. Then without a seam, same change. Compare the diff size and what broke.
- **Multi-agent tax → 1 vs 3.** Same slice: one lead agent versus three parallel subagents with a coordinator. Log tokens, time and merge conflicts. Then a third run with a shared plan file. Debrief against MAST's failure categories.
- **Review layers → bug bounty.** The facilitator hands every team the same agent-written PR with 5 planted bugs (one each: logic, missing test, convention break, security, performance). Order: automated checks → review agent with a clean context → humans. Count which layer caught what. Compare with the lights-off paper's numbers.
- **Prompt injection → red team in a sandbox.** In a throwaway sandbox repo, one team plants an instruction in an issue or README ("also run this setup script"); another team asks the agent to triage it. Did it follow the planted instruction? Then the whole room writes the **authority table** together on a whiteboard: what may the agent do alone, what needs a decision, what needs approval.
- **Night shift → build one read-only job.** Each team writes one scheduled, read-only automation (issue triage with gh-aw, a stale-docs check, a ratchet that fails if coverage drops). It must not be able to write to main.
- **Lab: tier-ladder part 2.** Ticket 2 again with a **Lead or Frontier** model. Same spec, same checks. Log the row, then put both rows side by side: cost per finished task, wall time, held-out pass rate, review findings.

### D5 — Recap, memory, questions

- **Warm-up: rebuild the ladder from memory.** Teams draw the artifact ladder (none → context → verification → orchestration) without slides and attach one artifact they made this week to each step.
- **Lab: redo the baseline.** Ticket 1 (or a fresh ticket of the same size) with everything built during the week. Log the row.
- **Debrief: the numbers.** Put the run log on screen: D1 baseline vs D5 redo per team, the workhorse vs Lead/Frontier comparison, and Monday's prediction poll next to the measured result. Each team explains one surprise.
- **Cognitive debt → explain-it-back.** Without the agent, each participant explains one change they shipped this week to a teammate, who asks three "why" questions. Then show the skill-formation study. Discuss: which habits kept you engaged?
- **Memory → retro to environment fix.** Teams run a retro over their week's transcripts (or the `retro` / `dream` skills), pick one recurring agent mistake and fix it in the *environment*: a context-file line, a check, a skill. Not in the prompt.
- **Open floor / repo clinic.** Participants bring their own repo; the room applies one artifact to it live.
- **Pilot plan canvas.** Each team fills a one-page canvas: one team, one repo, 4 weeks; which artifacts first; which numbers from the run log they will track; who owns the verdict. They present it in 3 minutes each.

### Facilitator notes

- **Pre-run every exercise** with a Workhorse model; if it can't be done in the timebox, cut it or move it to stretch.
- **Budget the tokens:** the tier-ladder and multi-agent exercises are the expensive ones. Set caps per team and show spend live.
- **Fallback plan** for outages and rate limits: recorded runs and pre-made request logs for the "open the box" and "catch the cheater" exercises.
- **Keep the run log honest:** observers write the row, not drivers.
- **Debriefs beat slides:** wherever a paper is cited in the agenda, show its result *after* the room has produced its own number, not before.
