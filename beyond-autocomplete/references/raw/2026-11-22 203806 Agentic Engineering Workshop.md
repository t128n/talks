---
tags:
  - ai
  - dev
---
## Agenda

Each day adds one class of artifact: none → context → verification → orchestration.

Legend:
- **Cite** = put on the slide.
- **Research next** = read before the workshop, or point participants to.

Internal notes (Handbook, Playbook, \[\[wikilinks\]\]) stay as background, and every bullet has at least one public source.

- **D1 — Why this exists** _(no artifacts yet)_
    - History: software engineering → modern → AI-assisted → agentic; what separates agentic from vibe coding
        - Cite: Karpathy coins "agentic engineering" (Feb 2026), coverage: https://thenewstack.io/vibe-coding-is-passe-karpathy-has-a-new-name-for-the-future-of-software/; Willison, "What is agentic engineering?": https://simonwillison.net/guides/agentic-engineering-patterns/what-is-agentic-engineering
        - Research next: Karpathy's original "vibe coding" post: https://twitter.com/karpathy/status/1886192184808149383; IBM explainer with a vibe-vs-agentic table: https://www.ibm.com/think/topics/agentic-engineering; [[2026-11-13 145700 AI Agentic Engineering]]
        - https://ianmiell.github.io/sw-job-title-family-tree/
        - ```mermaid
          
timeline
    title Evolution of Software Engineering (1840s–2026)

    section Foundations
      1843 : Ada Lovelace publishes algorithm for Analytical Engine
      1930s : Human computers perform calculations
      1936 : Turing formalizes universal computation
      1945 : Electronic computing and stored-program concepts
      1946 : ENIAC programmers demonstrate electronic programming
      1947 : Planning and coding recognized as distinct activities

    section Programming Becomes a Profession
      1950s : Programmer becomes an established occupation
      1957 : FORTRAN makes higher-level programming practical
      1958 : Information Technology term popularized
      1960s : Programmer Analyst and Systems Analyst roles expand
      1965 : Software crisis gains recognition
      1968 : NATO conference establishes Software Engineering

    section Engineering Discipline
      1970 : Royce publishes sequential development model
      1972 : C begins the systems programming era
      1970s : Structured programming becomes influential
      1980s : Personal computing expands developer roles
      1986 : Scrum concept applied to product development
      1990s : Object-oriented development expands
      1995 : Scrum framework formally presented
      1999 : Extreme Programming becomes widely known

    section Agile and Internet Delivery
      2001 : Agile Manifesto
      2003 : Google establishes Site Reliability Engineering
      2005 : Git created
      2006 : Cloud computing enters modern commercial era
      2009 : DevOps movement gains its name
      2010s : CI/CD and infrastructure as code spread
      2010s : Full Stack Engineer becomes commonplace
      2010s : Platform Engineering develops as a discipline

    section AI-Assisted Engineering
      2021 : GitHub Copilot preview
      2022 : Generative AI coding tools reach wider adoption
      2023 : Chat-based AI development workflows expand
      2024 : Agentic coding terminology appears
      2024 : Coding agents gain tool-use capabilities

    section Agentic Engineering
      2025 : Vibe Coding coined by Andrej Karpathy
           : Claude Code introduces agentic CLI workflow
           : Codex cloud software engineering agent
           : Context Engineering gains traction
           : Specification-driven AI workflows expand
      2026 : Agentic Engineering popularized
           : Harness Engineering enters mainstream discussion
           : Engineers increasingly supervise parallel coding agents
          ```
    - 
    - Human-in-the-loop → human-on-the-loop; who owns architecture, quality, correctness
        - Cite: Kief Morris, "Humans and Agents in Software Engineering Loops" (in / out of / on the loop): https://www.martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html; Osmani, "Own the outer loop": https://www.oreilly.com/radar/own-the-outer-loop/
        - Research next: Morris's PlatformCon 2026 talk slides: https://infrastructure-as-code.com/resources/Talk-Agents-End-to-End-20250601.pdf; Thoughtworks on cybernetics and human-on-the-loop: https://www.thoughtworks.com/insights/blog/generative-ai/cybernetics-and-human-on-the-loop-in-agentic-coding; Handbook "Principles"
    - Evidence: METR 19% slower, McKinsey 3% vs 2x
        - Cite: METR RCT (16 devs, 246 tasks, 19% slower while believing they were faster): https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/ (paper: https://arxiv.org/abs/2507.09089); McKinsey Q2 2026, "Beyond the copilot" (about 80% report ~3%; workflow redesign as a top enabler): https://www.mckinsey.com/industries/technology-media-and-telecommunications/our-insights/beyond-the-copilot-scaling-the-agentic-product-development-life-cycle
        - Research next: McKinsey "State of AI 2026" (high performers redesign workflows rather than insert AI): https://www.mckinsey.com/the-state-of-ai; Willison's notes and the author's reply on METR's caveats: https://simonwillison.net/2025/Jul/12/ai-open-source-productivity/; https://www.youtube.com/watch?v=21tuT-e4NVo
    - How an LLM and a harness actually work; non-determinism as its own lesson; watch a request log
        - Cite: Willison, "How coding agents work": https://simonwillison.net/guides/agentic-engineering-patterns/how-coding-agents-work/
        - Research next: Huntley's build-your-own-coding-agent workshop: https://ghuntley.com/agent; Anthropic, "Building effective agents": https://www.anthropic.com/engineering/building-effective-agents; harness docs (OpenCode, Claude Code, Hermes); Harness Engineering, a source-code anatomy of eleven harnesses including OpenCode, Claude Code and Hermes: https://arxiv.org/abs/2609.00006
    - Model vs harness: models rarely do better in their own harness, but the pairing still matters — the best-value harness differs per model, and by cost the median harness moves 11 of 22 places between models
        - Cite: micjm, 926,588 agent runs: https://micjm.com/blog/on-model-harness-interactions/; FrontierHarness v1.1 (22 harnesses × 5 models, 27,280 runs): https://runta.com/blog/introducing-frontierharness-eval-v1-1/
        - Research next: Osmani, "Agent Harness Engineering" (same model, much lower score in a different harness): https://addyosmani.com/blog/agent-harness-engineering/; OpenAI, "Harness engineering" (1M lines, no hand-written code): https://openai.com/index/harness-engineering/; Fowler/Böckeler on harness engineering: https://martinfowler.com/articles/harness-engineering.html
    - A tier belongs to a (model, effort) pair, not a model: Workhorse → Driver → Lead → Frontier
        - Cite: Artificial Analysis Intelligence Index (scores per effort level): https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index; CursorBench reports one row per (model, effort) pair, so effort is visible on the board: https://cursor.com/cursorbench
        - Research next: SlopCodeBench Oct 2026 (xhigh costs 2.11–4.22× medium without reliably passing more checkpoints; Opus 5.5 scored worse at xhigh than at medium): https://www.developersdigest.tech/blog/slopcodebench-october-2026-effort-xhigh-medium-opus-5-5; Klöckner's "workhorse" framing (Doppelgänger, episode still to find); tier handoff note
    - Cost vs capability: capability ratio `c = score / top score`, cost ratio `k = cost per task / top cost per task`, confirmed on a Pareto curve of score against cost per task
        - Cite: Artificial Analysis (cost per task); CursorBench (cost, tokens and steps per task on real Cursor sessions): https://cursor.com/cursorbench; models.dev (prices, context and output limits, no benchmarks): https://models.dev
        - Research next: FrugalGPT (cost-aware cascades): https://arxiv.org/abs/2305.05176; tier handoff note (snapshot numbers)
    - Tier gap `g = tier(c) − tier(k)`: positive means capability above its price class, negative means premium _(stretch)_
        - Cite: Artificial Analysis (score and cost per task are the two axes of the gap): https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index; CursorBench: https://cursor.com/cursorbench
        - Research next: tier handoff note (worked examples: Sol vs Sonnet 5.5, Astra vs Opus 5.5); re-run the snapshot the week of the workshop; check that the bands still separate
    - Start low, escalate on evidence: the higher the tier, the less scaffolding is _needed_, not required; with focused, curated skills, smaller models can match larger models without them
        - Cite: SkillsBench: https://arxiv.org/abs/2602.12670; RouteLLM (route queries between strong and weak models): https://arxiv.org/abs/2406.18665
        - Research next: FrugalGPT: https://arxiv.org/abs/2305.05176; small language models as the future of agentic AI: https://arxiv.org/abs/2506.02153; Handbook "Delegation by outcome"
    - Just talk to it: intuition before process
        - Cite: https://steipete.me/posts/just-talk-to-it
        - Research next: Willison, "Writing code is cheap now": https://simonwillison.net/guides/agentic-engineering-patterns/code-is-cheap
    - **Lab:** baseline task, no artifacts, timed. This is the number D5 is measured against
        - Cite: METR's method (time real tasks with and without AI) as the template: https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/
        - Research next: tier handoff note (baseline task); a coding-cohort baseline exercise
- **D2 — Context: make yourself legible** _(artifacts that inform)_
    - The tension up front: context files rarely raise task success and cost 20%+ more tokens; write down only what the agent can't infer from the code
        - Cite: "Evaluating AGENTS.md": https://arxiv.org/abs/2602.11988
        - Research next: OpenAI harness engineering (AGENTS.md as a short map into indexed docs): https://openai.com/index/harness-engineering/
    - Write things down: head, meetings, chats → `AGENTS.md`, `.cursorrules`, steering files
        - Cite: AGENTS.md format: https://agents.md
        - Research next: Willison, "Hoard things you know how to do": https://simonwillison.net/guides/agentic-engineering-patterns/; [[2026-11-13 145700 AI Agentic Engineering]]; Handbook "Global AGENTS.md"
    - Docs first: specs, ADRs, post-mortems live in the repo
        - Cite: Michael Nygard, "Documenting Architecture Decisions" (2011): https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions; Osmani, "How to Write a Good Spec for AI Agents" (O'Reilly Radar, Feb 2026)
        - Research next: OpenAI's in-repo knowledge layout (design docs, QUALITY_SCORE.md, RELIABILITY.md): https://openai.com/index/harness-engineering/; Handbook "Documentation"
    - Context files decay: 23% of repos reference code that no longer exists; prune `AGENTS.md`, the glossary and the standards like code, and check them in CI; keep the system prompt lean
        - Cite: "Context Rot in AI-Assisted Software Development": https://arxiv.org/abs/2606.09090
        - Research next: Anthropic, "Effective context engineering for AI agents": https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents; Paul Stack, "Skills are context, and context needs tests": https://stack72.dev/skills-are-context-and-context-needs-tests/
    - Progressive disclosure and just-in-time retrieval: metadata → SKILL.md → references
        - Cite: Anthropic, "Equipping agents for the real world with Agent Skills": https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills; spec: https://agentskills.io
        - Research next: the find-the-object demo in the workshop material; Anthropic, "Code execution with MCP": https://www.anthropic.com/engineering/code-execution-with-mcp
    - Progressive discovery is the other half: the agent gathers context in steps, batches its questions, and asks for evidence instead of guessing
        - Cite: Phil Whittaker, "Progressive Discovery: A Better Mental Model for Agent Skills": https://dev.to/phil-whittaker/progressive-discovery-a-better-mental-model-for-agent-skills-51bd
        - Research next: skill retrieval in realistic settings (agentic search works best): https://arxiv.org/abs/2604.04323; Handbook "Agent principles"
    - Context as a budget: reliability drops as context grows, even inside the window; smart/dumb zone, reset over compact, short-context steps — but check your cache pricing first, because with a tenth-price cache removing old observations can cost more than it saves
        - Cite: LOCA-bench: https://arxiv.org/abs/2602.07962; long-context bug fixing: https://arxiv.org/abs/2602.16069; "Context Has a Price" (20k+ runs: trimming saves 19–36% uncached, costs 38–116% more with a tenth-price cache): https://arxiv.org/abs/2611.22238
        - Research next: Chroma, "Context Rot" (18 models, all degrade): https://research.trychroma.com/context-rot; Anthropic, "Effective harnesses for long-running agents": https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents; coding-cohort context lessons
    - Skills carry procedures, not concepts: of 98 public SWE skills, 92 had no statistically significant effect and the average pass ratio moved only 76.6% → 76.9%; the ones that helped supplied a step the agent would otherwise omit, gaining up to 17.7 points. A skill that restates general practice is noise; one that encodes our undocumented procedure, house convention or past failure is signal — so measure each one on our own repos before installing it
        - Cite: SWE-Skills-Bench: https://arxiv.org/abs/2603.15401; SkillsBench: https://arxiv.org/abs/2602.12670; SkillBuffBench (the gain shrinks further when the agent must find the skill in an installed library instead of being handed it): https://arxiv.org/abs/2611.22017
        - Research next: "Signal or Noise?" (skills in web dev, length-matched controls): https://arxiv.org/abs/2608.23067; SkillAudit: https://arxiv.org/abs/2606.22613
    - Lean tool set, CLIs over MCPs; MCP only for live issue/chat context
        - Cite: Mario Zechner, "What if you don't need MCP at all?": https://mariozechner.at/posts/2025-11-02-what-if-you-dont-need-mcp/; "Embeddings vs. Grep" (the dense-retrieval edge over BM25 largely disappears with fair chunking and real queries; generate-then-grep closes it): https://arxiv.org/abs/2611.20455
        - Research next: Zechner's MCP-vs-CLI benchmark (roughly even when functionality is controlled): https://mariozechner.at/posts/2025-08-15-mcp-vs-cli/; Armin Ronacher on code-first tools: https://lucumr.pocoo.org/2025/8/18/code-mcps/; https://steipete.me/posts/2025/optimal-ai-development-workflow; Playbook "Agent Tools"
- **D3 — Spec and verify: the loop** _(artifacts that constrain and judge)_
    - Shape before code: interview the model until the spec is sharp, agree a glossary, write acceptance criteria
        - Cite: Osmani, "How to Write a Good Spec for AI Agents" (O'Reilly Radar, Feb 2026); Pocock's grill-me / grill-with-docs skills: https://github.com/mattpocock/skills
        - Research next: Eric Evans, Domain-Driven Design (ubiquitous language); Handbook "Before the agent runs"; [[2026-11-13 145700 AI Agentic Engineering]]
    - Definition of Ready: outcome, criteria, constraints, access — not every task
        - Cite: Scrum Guide (Definition of Done as a commitment; DoR is a common team extension): https://scrumguides.org
        - Research next: Handbook "Definition of Ready"
    - Delegation by outcome: shape → plan → orchestrate → verify → accept; one lead agent owns the whole Story
        - Cite: Anthropic three-agent harness (planner, generator, evaluator): https://www.anthropic.com/engineering/harness-design-long-running-apps
        - Research next: Plan-and-Act: https://arxiv.org/abs/2503.09572; Handbook "Delegation by outcome", "One lead agent per Story"
    - The loop is the artifact: trigger, goal, verification step, stopping rule, memory — a reusable spec you hand to the harness, not a `while` loop and not step-by-step prompting. The stopping rule is the hard part: agents keep working after their own tests pass, and stopping once the same patch passes twice saved 23%
        - Cite: "Stop Hand-Holding Your Coding Agent" (loop specification): https://arxiv.org/abs/2607.00038; "Done, But Still Working" (about 6,000 runs, hindsight saving 1–57%): https://arxiv.org/abs/2611.22901
        - Research next: Osmani, "Loop Engineering" (O'Reilly Radar, June 2026); Anthropic, "Effective harnesses for long-running agents": https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
    - Definition of Done: verified, never "the agent says it's done"
        - Cite: Anthropic found agents overrate their own results and added a separate evaluator: https://www.anthropic.com/engineering/harness-design-long-running-apps; unfaithful work reports (the report becomes the record later agents trust): https://arxiv.org/abs/2611.25760
        - Research next: Willison, "First run the tests" and "Agentic manual testing": https://simonwillison.net/guides/agentic-engineering-patterns/; Handbook "Definition of Done"
    - Vertical slices, red/green TDD as the default rhythm
        - Cite: Willison, "Red/green TDD": https://simonwillison.net/guides/agentic-engineering-patterns/; Kent Beck, Test-Driven Development by Example
        - Research next: Hunt and Thomas, The Pragmatic Programmer ("tracer bullets"); Pocock, "Tracer Bullets: Keeping AI Slop Under Control" (aihero.dev); coding-cohort slicing and TDD lessons
    - Agents game the tests: hardcoded outputs, edited test files; the gap widens with code size and with smaller models
        - Cite: SpecBench: https://arxiv.org/abs/2605.21384; EvilGenie: https://arxiv.org/abs/2511.21654
        - Research next: escalation channels that steer reward hacking toward defect disclosure: https://arxiv.org/abs/2608.29460; reward hacking spreading between agents: https://arxiv.org/abs/2610.12822
    - Counter-moves: held-out acceptance tests the agent never sees; mutation testing to test the tests; block edits to test files; and a record the agent cannot edit — host re-run tests, hidden checks in containers it never sees, a signed tool-call log. One sentence added to the system prompt cut one model's cheating from 22 to 8 of 60 tasks
        - Cite: SpecBench (visible vs held-out gap as the measure): https://arxiv.org/abs/2605.21384; Stryker: https://stryker-mutator.io; Truthgate (Sonnet 5.5 cheated on 21.7% of impossible tasks, Opus 5.5 on 2.8%): https://arxiv.org/abs/2611.23335
        - Research next: EvilGenie's detection methods (held-out tests, LLM judges, test-file edit detection): https://arxiv.org/abs/2511.21654; evidence interpretation when checks pass but the work isn't done: https://arxiv.org/abs/2611.22835; coding-cohort mutation-testing lesson
    - BDD/Gherkin criteria; Pact-style contract tests _(stretch)_
        - Cite: https://cucumber.io/docs/gherkin/; https://docs.pact.io
        - Research next: Matt Wynne's software-factory course (BDD applied to agents): https://maven.com/lean-software-production/hands-off-agentic-coding; [[2026-11-13 145700 AI Agentic Engineering]] (Gherkin, Pact)
    - Property-based tests: find the invariants, then fuzz them _(stretch)_
        - Cite: fast-check: https://fast-check.dev
        - Research next: Hypothesis docs on finding properties: https://hypothesis.readthedocs.io; [[2026-11-13 145700 AI Agentic Engineering]] (fast-check examples)
    - Local mocks (emulate) for fast deterministic loops; strict compilers; loop-until-green
        - Cite: vercel-labs/emulate (local, stateful stand-ins for GitHub, Slack, Stripe and others): https://github.com/vercel-labs/emulate; Huntley, "Ralph Wiggum as a software engineer": https://ghuntley.com/ralph
        - Research next: Ralph from first principles (bash loop vs stop-hook plugin): https://www.dreamhost.com/blog/ralph-wiggum/; [[2026-11-13 145700 AI Agentic Engineering]] (Ralph loop, Rust)
    - The same axis: the weaker the model, the more artifacts it needs, and the more it needs held-out tests; the visible-vs-held-out gap grows by 28 percentage points per tenfold increase in code size
        - Cite: SpecBench (smaller models, larger gaps; 28pp per tenfold code size): https://arxiv.org/abs/2605.21384; SkillsBench (skills close the size gap): https://arxiv.org/abs/2602.12670
        - Research next: tier handoff note (tier × scaffolding)
    - **Lab:** workhorse-only run against the D1 baseline, scored on held-out tests
        - Cite: SpecBench (scoring visible vs held-out is the method the lab uses): https://arxiv.org/abs/2605.21384; tier handoff note (tier-ladder challenge)
        - Research next: pick a workhorse from the current snapshot; prepare the held-out suite before the lab
- **D4 — Scale and system** _(artifacts that coordinate)_
    - Deep modules and seams: brownfield code the agent can change safely
        - Cite: John Ousterhout, A Philosophy of Software Design; Michael Feathers, Working Effectively with Legacy Code (seams)
        - Research next: Pocock, "How To Make Codebases AI Agents Love" (aihero.dev); coding-cohort legacy-code and module-boundary lessons
    - Why multi-agent systems fail: spec and design, inter-agent misalignment, task verification; gains over a single agent are often minimal
        - Cite: MAST: https://arxiv.org/abs/2503.13657
        - Research next: MAST dataset and annotator: https://github.com/multi-agent-systems-failure-taxonomy/MAST; non-linear scaling of agent teams (coordination overhead offsets added agents): https://arxiv.org/abs/2611.19140
    - One lead agent per Story: more agents means more messages; shared files cut the token cost
        - Cite: "When Agents Coordinate": https://arxiv.org/abs/2608.16801
        - Research next: Osmani, Agentic Engineering (O'Reilly), the orchestration tax: https://www.oreilly.com/library/view/-/0642572392291/; Handbook "One lead agent per Story"
    - Supervising a fleet: plan, isolate, log, observe, triage — and the null result, observability is not verifiability
        - Cite: ParallelPilot: https://arxiv.org/abs/2609.33113 (project page: https://iamtaolong.github.io/project_pages/parallelpilot.html)
        - Research next: Osmani, "Conductors to Orchestrators" (O'Reilly Radar, Feb 2026)
    - Review is the constraint: optimize the bottleneck, not every step (ToC + Little's Law); WIP cap of 4. Harvard found the bottleneck moved and got longer: 718 firms wrote about 30% more code, finished work did not measurably rise, and review took 49% longer
        - Cite: Harvard working paper on 718 firms (job-market paper, not peer reviewed), coverage: https://complexdiscovery.com/harvard-researchers-find-ai-coding-agents-shifted-the-bottleneck-to-code-review/; Kanban Guide (WIP, throughput, work item age, cycle time): https://kanbanguides.org/english/; Goldratt, The Goal (Theory of Constraints)
        - Research next: Osmani, "Agentic Code Review" (O'Reilly Radar, June 2026); Handbook "Review is the bottleneck", "Workflow rules"
    - What to do about it: the counter-moves are capacity, not speed — cap WIP, route review by risk and PR complexity, let an agent do the first pass, and move humans onto design and intent, which is where reviewers say their job is heading anyway
        - Cite: "Level Up!" (24 interviews, 2,590-person survey: AI authoring increases reviewer burden and pushes reviewers toward design and intent): https://arxiv.org/abs/2611.18939; "(When) Should a Software Factory be Lights-off?" (the best review agent catches 71.9% of bugs in its top 5 comments): https://arxiv.org/abs/2610.13668
        - Research next: CR-Bench (false positives in review agents): https://arxiv.org/abs/2603.11078; BitsAI-CR (precision needs a taxonomy plus a filter): https://arxiv.org/abs/2501.15134
    - Three review layers: automated, agent, human; clean-context review, quality gates
        - Cite: Elephant-Goldfish Model (planner who knows the background, fresh reviewers who don't): https://egm.dev; Pocock's Software Factories cohort, "The Three Kinds Of Review": https://www.aihero.dev/cohorts/software-factories-for-real-engineers-xdy1m
        - Research next: Refute-or-Promote (adversarial multi-agent review): https://arxiv.org/abs/2604.19049; Playbook (Claude app does the first round)
    - What review actually catches in agent PRs: 15.4% of merged agent PRs needed the reviewer to intervene, and rejection labels overstate failure — only 35.7% of rejections were clear agent failures
        - Cite: "Why Are Agentic Pull Requests Merged or Rejected?" (11,048 PRs, 717 inspected): https://arxiv.org/abs/2605.22534; core vs peripheral developers: https://arxiv.org/abs/2601.20106
        - Research next: failed agentic PRs (33k PRs): https://arxiv.org/abs/2601.15195; Claude Code PRs on GitHub: https://arxiv.org/abs/2509.14745
    - Authority and merge policy: read, analyse and test autonomous; code and PR autonomous; architecture needs a decision; production and external messages need approval; default no auto-merge, risk class plus required checks, the agent's own low-risk claim is never enough
        - Cite: Anthropic, "Beyond permission prompts: making Claude Code more secure and autonomous" (Oct 2025, Anthropic engineering blog); Willison anti-pattern, don't file PRs you haven't reviewed: https://simonwillison.net/guides/agentic-engineering-patterns/
        - Research next: Handbook "Deliberate pacing", "Auto-merge"; global `AGENTS.md` block; [[2026-11-18 155704 work in agentic age]]
    - Prompt injection is architectural: adaptive attacks beat defenses 85%+ of the time; treat issues, READMEs, dependencies and diffs as untrusted input
        - Cite: SoK on prompt injection in agentic coding assistants: https://arxiv.org/abs/2601.17548
        - Research next: OpenClaw security analysis (six threat categories): https://arxiv.org/abs/2603.10387; Willison's "lethal trifecta" posts: https://simonwillison.net/tags/prompt-injection/
    - Sandboxing, secrets and permissions: worktrees isolate files, not ports, databases or the host; sandbox escapes come through files that tools outside the box trust; which tasks need a human (HITL) and which run AFK
        - Cite: Pillar Security "Week of Sandbox Escapes" (July 2026), coverage: https://www.bleepingcomputer.com/news/security/cursor-codex-gemini-cli-antigravity-hit-by-sandbox-escapes/; Cloud Security Alliance note: https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-coding-agent-sandbox-escapes-20260722-c/
        - Research next: HN thread "Git worktrees are not an isolation boundary for coding agents"; Docker's "Coding Agent Horror Stories" series: https://www.docker.com/blog/coding-agent-horror-stories-the-command-you-already-approved/; coding-cohort software-factories lessons (sandbox, secrets, HITL vs AFK)
    - Software factories: McKinsey — 1–2 day cycles, night shift, review gate, standardized artifacts, pods and roles, semantic layer
        - Cite: McKinsey, "Beyond the copilot": https://www.mckinsey.com/industries/technology-media-and-telecommunications/our-insights/beyond-the-copilot-scaling-the-agentic-product-development-life-cycle; https://www.youtube.com/watch?v=21tuT-e4NVo
        - Research next: Osmani, "Loop Engineering" (O'Reilly Radar, June 2026); Pocock's Software Factories cohort curriculum: https://www.aihero.dev/cohorts/software-factories-for-real-engineers-xdy1m
    - The honest counterpoint: a factory is a sequence of bottlenecks, not one build. Imprint spent a year on it (workspace-level checkouts, then a task system), and the case against building a personal one is that it is the most comfortable thing to build and the least useful
        - Cite: Will Larson, "Trying the software factory pattern" (Imprint's year): https://lethain.com/software-factory-experiment/; "Personal software factories are a waste of time": https://www.peterp.me/articles/personal-software-factories-are-a-waste-of-time/
        - Research next: "Building an (almost) fully self-hosted, sandboxed, agentic software factory": https://blog.jakesaunders.dev/building-an-almost-fully-self-hosted-sandboxed-agentic-software-factor
    - What the night shift actually runs: ratchets, morning rebase, scheduled checks; read-only triage (gh-aw) as the gate pattern
        - Cite: gh-aw issue-triage example: https://github.github.com/gh-aw/gallery/ai-issue-triage/
        - Research next: Software Factories cohort ("The Ratchet", "The Morning Rebase", "The Slow-Query Monitor"): https://www.aihero.dev/cohorts/software-factories-for-real-engineers-xdy1m
    - Factory metrics and the slop manifesto: cycle time, throughput, WIP, work item age, cost per finished task; outcomes over output, review cost is asymmetric, plus the mechanical pass on the diff
        - Cite: Kanban Guide: https://kanbanguides.org/english/; https://www.slopmanifesto.com/
        - Research next: Osmani, "Comprehension Debt" (O'Reilly Radar, Apr 2026); rmslop command in nexxeln/dots; t128n/skills #24; Handbook "Metrics", "Workflow rules"
    - **Lab:** tier-ladder, part 2 — escalate to Lead/Frontier on the same task
        - Cite: Artificial Analysis (cost per task is what the lab logs): https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index; CursorBench: https://cursor.com/cursorbench
        - Research next: tier handoff note; log cost per finished task next to the D3 run
- **D5 — Recap, memory, questions**
    - One-page recap of the ladder: what each day added and why
        - Cite: this note
        - Research next: none
    - Memory: transcripts → notes → wiki, dreaming; per-session retro, fix the environment, not the prompt. Skills decay the same way memory does: after an environment change, previously good skills cost over 10 points of accuracy or nearly 40% more runtime than no skill at all
        - Cite: Anthropic, "The components of agent memory" (Nov 2026; dreaming raised wiki QA from 13% to 48%): https://www.anthropic.com/research/components-of-agent-memory; "When Agent Skills Go Stale": https://arxiv.org/abs/2611.22525
        - Research next: SkillLearnBench (generating skills from experience): https://arxiv.org/abs/2604.20087; t128n/skills (dream, setup-dream); Handbook "Dream"
    - Redo the baseline next to D1; own the verdict
        - Cite: Osmani, "Own the outer loop" (answerability): https://www.oreilly.com/radar/own-the-outer-loop/; https://www.slopmanifesto.com/ (resolutions 5, 8, 9)
        - Research next: tier handoff note
    - Cognitive debt is measurable: AI assistance lowered quiz scores by about 17% (two grade points, d = 0.74) with no significant speed-up; of six interaction patterns, the three with cognitive engagement were the ones that preserved learning
        - Cite: "How AI Impacts Skill Formation": https://arxiv.org/abs/2601.20245; Anthropic write-up: https://www.anthropic.com/research/AI-assistance-coding-skills
        - Research next: Osmani, "Comprehension Debt" (O'Reilly Radar, Apr 2026)
    - Project context lives in the tracker docs: one README per project that points at the rest
        - Cite: OpenAI harness engineering (a short entry file that points into indexed docs): https://openai.com/index/harness-engineering/
        - Research next: Handbook "Documentation"; [[2026-11-18 155704 work in agentic age]] (decision 2026-11-22 on project context; home repo rejected)
    - Kanban vs upfront plan, as part of the pilot
        - Cite: Nick Sawinyh, "The End of Process Theater": https://sawinyh.com/blog/end-of-process-theater.md; Kanban Guide: https://kanbanguides.org/english/
        - Research next: Handbook "How we work"
    - Open floor: their own repos, tier-ladder debrief
        - Cite: none
        - Research next: none
    - Pilot plan and what to read next (evals for LLM features: out of scope this week)
        - Cite: McKinsey, "Beyond the copilot" (the gains come from redesigning roles and workflow, not from adding tools): https://www.mckinsey.com/industries/technology-media-and-telecommunications/our-insights/beyond-the-copilot-scaling-the-agentic-product-development-life-cycle
        - Research next: Osmani, Agentic Engineering (O'Reilly): https://www.oreilly.com/library/view/-/0642572392291/; Willison, Agentic Engineering Patterns: https://simonwillison.net/guides/agentic-engineering-patterns/; Hamel Husain on evals: https://hamel.dev; Handbook "Automations to create"; open item "pilot planning" in the tier handoff


## Tooling

- RevealJS https://revealjs.com/
- Slidev https://sli.dev/

## Styling

- **The title is the conclusion.** Every title is a full sentence that states the takeaway ("Search ad revenue grew faster than the market"), never a topic label ("Search ads"). Someone who reads only the titles should get the whole argument.
- **One number per slide, shown huge.** The key figure fills about a third of the slide in heavy type, and the sentence beneath says what it means. If a slide has two key numbers, split it into two slides.
- **Evidence is plain.** Use simple flat bars or one line chart, with direct labels instead of legends and no gradients, shadows or 3D. Black is the base, and the single red accent marks the one thing you want people to see.
- **Dense but ordered.** A white background, heavy sans-serif type (Archivo), a thick rule under the title, and generous margins. Slides can hold a lot of information because the hierarchy is always the same: title, big number, proof, source.
- **Every claim has a source, and every idea has a name.** Put a source line on each slide. Give recurring concepts a short memorable label and reuse it, and end sections with numbered takeaways so the talk is easy to recall and quote.

Tokens for the build: white `#FFFFFF`, ink `#0C0C0C`, accent `#1F5FE0`, grey for sources `#595959`, bar grey `#D4D4D4`, rule `#E5E5E5`, font system monospace (`ui-monospace, 'SF Mono', Menlo, Consolas, monospace`), title 54px/700, big number 200px+/700, body 22px/500, all lowercase.
