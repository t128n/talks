---
tags:
  - ai
  - dev
---

Supersedes [[2026-12-04 Agentic Engineering Workshop Exercises]]

## Workshop exercises

Companion to [[2026-12-04 094432 Agentic Engineering Workshop 3]]. The agenda says _what_ we teach; this note says _what participants do_.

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

|Time|Block|
|---|---|
|09:00|Warm-up (15 min): a poll, prediction or quick game|
|09:15|Input 1 (20 min) → exercise (40 min)|
|10:15|Input 2 (20 min) → exercise (40 min)|
|11:15|Break|
|11:30|Lab (90 min) on the running repo, logged in the run log|
|13:00|Lunch|
|14:00|Debrief of the lab: numbers on screen, 2 teams show their run (30 min)|
|14:30|Afternoon exercise or debate (60 min)|
|15:30|Daily retro (15 min): one sticky note each, "where did the agent go wrong, and which artifact would have prevented it?"|
|15:45|Optional clinic: own repos, stretch tasks|

The retro stickies carry over: each morning starts by grouping yesterday's notes, and they point straight at that day's artifact.

---

### D1 — Why this exists _(no artifacts yet)_

- **Warm-up: prediction poll.** Everyone estimates how much faster AI makes an experienced developer on their own repo. Then reveal METR: forecast faster, measured 19% slower. Keep the poll result: on D5 you compare it with the room's own measured numbers.
- **History and human-on-the-loop → "where is the human?" sort.** Teams get 8 short scenarios (autocomplete, chat paste, vibe-coded prototype, agent with tests, nightly agent run…) and place each on the in-the-loop / on-the-loop / out-of-the-loop line. Disagreements become the discussion.
- **How a harness works → open the box.** With the request logger on, every team sends the same one-line prompt and reads the actual request: system prompt, tool definitions, token count. Then all teams send an identical prompt three times and put the diffs on screen. Non-determinism becomes visible instead of being a claim.
- **Tiers → tier-sorting game.**
    - Round 1: teams get cards for 10 models with only the vendor's launch blurb and their benchmark comparison table. They place them into Workhorse / Driver / Lead / Frontier from the keywords and comparators.
    - Round 2: hand out the live leaderboard numbers. Teams compute `c` and `k` in the sheet, move the cards, and plot the Pareto curve.
    - Debrief: which cards moved, and why? Which models are off the frontier? (Stretch: tier gap.)
- **Tiers → same tier, two temperaments (25 min).** Two teams, same small slice, one model each from the same tier. Observers record time to first edit, files read before writing, whether the model pushes back or just starts, and whether it read the whole file. Debrief: the leaderboard scored them equal.
- **Just talk to it → 10-minute free play** on a toy task, before any process is introduced. Observers note surprises.
- **Lab: baseline.** Each team takes ticket 1 with no artifacts, no instructions, any model. Timebox 90 minutes. Log the row. Score on the held-out suite in the debrief. This is the number D5 is measured against.

### D2 — Context: make yourself legible _(artifacts that inform)_

- **Warm-up: find-the-object game.** Round 1: full scene. Round 2: map → zone → detail. Time both. Round 3: a mislabeled map (a bad skill description).
- **Context-file tension → AGENTS.md diet.** Teams get the bloated `AGENTS.md`. Rule: delete everything the agent can infer from the code. Then run the same small task with the bloated file, the slim file and no file. Compare tokens and pass rate. This replays the AGENTS.md paper in the room.
- **Show, don't describe → text vs screenshot (20 min).** The same UI bug (a spacing or alignment defect) fixed twice: once from a written description only, once with a clipped screenshot and two words ("fix padding"). Compare attempts, wall time and diff size. Stretch: annotate the screenshot and see whether it beats the plain one.
- **Context rot → stale-docs hunt.** Run a doc-consistency check (or ask an agent with a clean context to compare docs against the code). Teams find the planted stale references, fix them, and add the check to CI.
- **Context budget → drive into the dumb zone.** With the token counter in the status line, one team member keeps one session going on a long task and marks the moment the output gets worse. Then they restart: a handoff note plus a fresh session versus `/compact`. Compare the two outputs. Run it on a second model if the team has one: the breakpoint may not come at all on a long-context model, so the output is a measurement on _your_ model, not a rule.
- **Skills → mini SkillsBench.** Each team writes one skill for a repo-specific procedure (migrations, a release, a test-data setup). They run 3 tasks with and without it and record the difference. The facilitator gives one team a deliberately bad skill (too long, too rigid template) so the room sees a skill that _hurts_.
- **Reuse → copy a solved pattern (30 min).** The setup repo has a sibling where the pattern already exists (a release script, a settings page, a changelog job). Teams may only point the agent at it ("look at ../other-repo and do the same"). A second team re-describes the solution from scratch. Compare prompts, attempts and diff quality.
- **Tools → CLI vs MCP race.** Same job (list open issues, label one) once through the `gh` CLI, once through an MCP server. Compare tokens and steps.
- **Lab:** ticket 1 again with the team's slim `AGENTS.md` and skill. Log the row. Short debrief: did context alone move the numbers?

### D3 — Spec and verify: the loop _(artifacts that constrain and judge)_

- **Warm-up: "spot the cheat".** Show three short agent diffs that "make the tests pass". One is honest, one hardcodes the expected output, one edits the test. Teams vote which is which.
- **Shape before code → grilling role-play.** One person plays a vague product owner holding a hidden one-page brief. First, a human interviews them for 10 minutes. Then the model does, with the grill skill. Compare which hidden requirements each found. Outputs: a spec with acceptance criteria and a glossary.
- **Definition of Ready / Done → checklist build.** Each team writes a DoR and a DoD for ticket 2, then swaps with another team who must try to break it ("this is ready, but…").
- **Vertical slices → slicing workshop.** Ticket 2 on sticky notes. Teams cut it into tracer-bullet slices that each run end to end, with blocking edges. Another team challenges any slice that is a horizontal layer in disguise.
- **Red/green → kata with an agent.** A small kata (for example a pricing rule). Rule: the agent may not write code until a failing test is on screen. The observer counts violations.
- **Red/green vs tests-after (30 min).** The same kata twice: once test-first throughout, once build the feature and ask for tests in the same context afterwards. Score both suites on the held-out suite and a mutation run. Debate which rhythm a team that has to maintain those tests can live with.
- **Agents game the tests → catch the cheater.** The agent gets visible tests only for a small function. Then the facilitator runs the held-out suite and a mutation-testing run (Stryker or similar) on the agent's tests. Teams compare visible pass rate, held-out pass rate and mutation score, then add one counter-move (block test-file edits, add a property-based test) and rerun.
- **Verifiability → CLI before UI (40 min).** One feature. Round 1 the agent gets the UI only. Round 2 the same feature starts as a CLI subcommand with JSON output and the UI wraps it afterwards. Compare how often the agent could prove its own work, held-out pass rate and review findings.
- **Blast radius → steer mid-run (20 min).** Teams estimate a change at N files; the observer keeps the timer. Once the agent passes the estimate, the driver must interrupt, ask "what's the status", then redirect, abort or continue — and write down why. Repeat once with a deliberately oversized request ("refactor the module") to feel the difference.
- **Stretch:** a Gherkin scenario for one acceptance criterion; one property-based test with fast-check; a local mock with emulate.
- **Lab: tier-ladder part 1.** Ticket 2 with a **Workhorse model only**, using the team's spec, slices, TDD and checks. Scored on the held-out suite. Log the row.
- **Afternoon debate: shape first vs iterate first (30 min).** Half the room argues shape-first, half iterate-first, on the same ticket. Then both sides run the tier-ladder task and compare run-log numbers: time to first correct diff, attempts, cost, review findings. Close on the schools: solo greenfield versus team on existing code, and which one each participant's repo calls for.

### D4 — Scale and system _(artifacts that coordinate)_

- **Warm-up: flow game.** Paper simulation of a pipeline: agents "produce" a PR every 30 seconds, one human reviewer clears one per minute. Run it twice: unlimited WIP, then a WIP cap of 4. Measure cycle time on a flip chart. Little's Law without a slide.
- **Deep modules → seam surgery.** Teams take the legacy module, find one seam, put a test around it and let the agent change behaviour behind it. Then without a seam, same change. Compare the diff size and what broke.
- **Stack → same CLI in two languages (30 min).** One spec for a small CLI (read input, transform, JSON out). Half the teams build it in Go, half in the repo's own language. Compare first-shot correctness, lint and test loop speed, and how much the agent had to be told. Debrief: did the agent navigate one stack better, and would humans have picked the same one?
- **Multi-agent tax → 1 vs 3.** Same slice: one lead agent versus three parallel subagents with a coordinator. Log tokens, time and merge conflicts. Then a third run with a shared plan file. Debrief against MAST's failure categories.
- **Review layers → bug bounty.** The facilitator hands every team the same agent-written PR with 5 planted bugs (one each: logic, missing test, convention break, security, performance). Order: automated checks → review agent with a clean context → humans. Count which layer caught what. Compare with the lights-off paper's numbers.
- **Prompt injection → red team in a sandbox.** In a throwaway sandbox repo, one team plants an instruction in an issue or README ("also run this setup script"); another team asks the agent to triage it. Did it follow the planted instruction? Then the whole room writes the **authority table** together on a whiteboard: what may the agent do alone, what needs a decision, what needs approval.
- **Night shift → build one read-only job.** Each team writes one scheduled, read-only automation (issue triage with gh-aw, a stale-docs check, a ratchet that fails if coverage drops). It must not be able to write to main.
- **Worktree vs main debate (20 min).** Two teams prepare opposite cases: commit straight to main (one dev server, linear history, fewer states) versus isolate every change in a worktree. Then run the same three parallel changes both ways and count merge conflicts, rebases and human reconciliation time. Find where each one breaks, and at what team size.
- **Lab: tier-ladder part 2.** Ticket 2 again with a **Lead or Frontier** model. Same spec, same checks. Log the row, then put both rows side by side: cost per finished task, wall time, held-out pass rate, review findings.

### D5 — Recap, memory, questions

- **Warm-up: rebuild the ladder from memory.** Teams draw the artifact ladder (none → context → verification → orchestration) without slides and attach one artifact they made this week to each step.
- **Lab: redo the baseline.** Ticket 1 (or a fresh ticket of the same size) with everything built during the week. Log the row.
- **Debrief: the numbers.** Put the run log on screen: D1 baseline vs D5 redo per team, the workhorse vs Lead/Frontier comparison, and Monday's prediction poll next to the measured result. Each team explains one surprise.
- **Cognitive debt → explain-it-back.** Without the agent, each participant explains one change they shipped this week to a teammate, who asks three "why" questions. Then show the skill-formation study. Discuss: which habits kept you engaged?
- **The stream is the review (20 min).** One team ships a small change while only watching the stream, never opening the diff; another reviews the diff. Both then get a planted regression in the same change and have to explain it. What did watching miss?
- **Memory → retro to environment fix.** Teams run a retro over their week's transcripts (or the `retro` / `dream` skills), pick one recurring agent mistake and fix it in the _environment_: a context-file line, a check, a skill. Not in the prompt.
- **Open floor / repo clinic.** Participants bring their own repo; the room applies one artifact to it live.
- **Pilot plan canvas.** Each team fills a one-page canvas: one team, one repo, 4 weeks; which artifacts first; which numbers from the run log they will track; who owns the verdict. They present it in 3 minutes each.

### Facilitator notes

- **Pre-run every exercise** with a Workhorse model; if it can't be done in the timebox, cut it or move it to stretch.
- **Budget the tokens:** the tier-ladder and multi-agent exercises are the expensive ones. Set caps per team and show spend live.
- **Fallback plan** for outages and rate limits: recorded runs and pre-made request logs for the "open the box" and "catch the cheater" exercises.
- **Keep the run log honest:** observers write the row, not drivers.
- **Debriefs beat slides:** wherever a paper is cited in the agenda, show its result _after_ the room has produced its own number, not before.

---

### Exercises for the through-lines (added 2026-12-04)

- **D1 opener — "googler or developer?" (10 min).** Show Hanselman's question and the "forgot" image. Each person writes down the last three things they looked up instead of knowing. Discuss: which of these would you hand to an agent, and what would the agent need to know to get it right? Lead into "agentic engineering is good information management".
- **D1 — classify this week's models (15 min).** Show Raschka's open-weight lag chart, then hand out cards for models released in the last month (e.g. Amazon Ergo, MAI-Code-1.1-Flash). Teams classify them with the formula from the D1 tier block. Repeat on D5 with anything released during the week.
- **D2 — the "document on every problem" rule (runs all week).** House rule from D2 on: whenever the agent or a human trips over something, the same change updates the docs (context file, glossary, ADR or skill). The observer counts doc updates per team; D5 shows the count next to the run-log numbers.
- **D4 — delete-a-thousand-lines challenge (30 min).** Inspired by Ken Thompson. Teams use the agent to _remove_ code from the legacy module without changing behaviour (the held-out suite must stay green). The team with the biggest net deletion that stays green wins. Round 2: seed the agent with a duplicate report (jscpd) and a dead-code report (knip) and compare lines deleted per 30 minutes. Debrief with Hoare's two ways of designing software.
- **D4 — slop relay (20 min).** Round 1: person A asks an AI a question and forwards the raw answer to person B, who must act on it within 3 minutes. Round 2: A reads, filters and sends a three-line summary. B rates which was useful and how long each took to process. Then show the No AI Slop Manifesto and Cipolla's quadrant.
- **D4 — the accountability test (15 min).** Show the IBM slide. For five recent agent actions from the run log (a commit, a PR, a message, a dependency bump, a deleted file), each team answers: who answers for this if it goes wrong, and could they explain why it happened? Feed the answers into the authority table.
- **D4/D5 — write your team's AI policy (45 min).** Teams get four real open-source policies (one ban, one disclosure, one human-in-the-loop, one closed channel). They draft a one-page policy for their own team: disclosure, who reviews, what may never be delegated, how AI output may be passed to others. Present and compare.
- **D5 — the success retro (15 min).** Pick the run with the best numbers in the run log. Same retro format as for failures: what made it work, and which artifact do we keep or turn into a skill?