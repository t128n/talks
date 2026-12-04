---
tags:
  - ai
---

## Raw Capture

Bist du auf Deutsch? Ja okay. Bogpost Idee. Oder allgemein aufschreiben, damit man das dokumentiert hat für AI Attic Engineering. Documentation first.
Oder Specdriven development, dass man zuerst die Dokumentation schreibt und anhand dieser Dokumentation das entwickeln lässt. Genau. Allgemein writ Things down und auch Retro Perspektiven durchführen lassen. Also dass man wirklich alles Kontext runterschreiben, damit er Agent damit arbeiten kann. Sich selber mehr oder weniger aus der Loop entfernen, den Agenten mehr alleine machen lassen. Ja.


source: https://youtu.be/qCheZDyFX2U?is=ZNyHso4gvm2au8V_


## Further Notes

- write docs first
- spec first development

>- **Behavior-Driven Development (BDD) & Contract Testing:** Defining executable specifications (`Given / When / Then` acceptance criteria and API contracts) before code generation to bound non-deterministic LLM outputs and automate verification.

- retroperspektiven nach sessions um das was nicht gut lief zu finden und gegenzusteuern
- **write things down.** all context that lives in head, team meetings, team chats -> into skill files or knowledge base the agent can query.


- use language that support agentic development (like rust, where the compiler leaves little to no room for errors)

> Style conventions, and failure post-mortems into version-controlled repository files (e.g., `AGENTS.md`, `.cursorrules`, Kiro steering files)
> connecting live issue/chat context via the Model Context Protocol (MCP)


* mock micro services locally
> **locally mocked microservices (service virtualization) so autonomous agents execute fast, deterministic build-test-fix loops locally without cloud latency or human supervision.**
-> vercel-labs/emulate.


* property based testing
	* **find axioms that always hold for a function**
	* e.g. function for string manipulation should not crash. use fuzzer to test it
```ts
import { describe, it, expect } from 'vitest';
import * as fc from 'fast-check';

// --- Example 1: Idempotency & Structural Invariants ---
function normalizeTags(tags: string[]): string[] {
  const cleaned = tags
    .map((t) => t.trim().toLowerCase())
    .filter((t) => t.length > 0);
  return Array.from(new Set(cleaned)).sort();
}

describe('normalizeTags', () => {
  it('is idempotent: f(f(x)) === f(x)', () => {
    fc.assert(
      fc.property(fc.array(fc.string()), (tags) => {
        const once = normalizeTags(tags);
        const twice = normalizeTags(once);
        expect(twice).toEqual(once);
      })
    );
  });

  it('never increases array length and strips whitespace/uppercase', () => {
    fc.assert(
      fc.property(fc.array(fc.string()), (tags) => {
        const result = normalizeTags(tags);
        expect(result.length).toBeLessThanOrEqual(tags.length);
        expect(result.every((t) => t === t.trim().toLowerCase() && t.length > 0)).toBe(true);
      })
    );
  });
});

// --- Example 2: Custom Domain Generators & Round-Trip Symmetry ---
interface SearchFilter {
  query: string;
  page: number;
  tags: string[];
}

declare function serializeFilter(filter: SearchFilter): string;
declare function parseFilter(raw: string): SearchFilter;

// Compose primitives into strongly-typed domain arbitraries
const filterArbitrary: fc.Arbitrary<SearchFilter> = fc.record({
  query: fc.string(),
  page: fc.integer({ min: 1, max: 10_000 }),
  tags: fc.array(fc.stringMatching(/^[a-z0-9-]+$/), { maxLength: 10 }),
});

describe('SearchFilter codec', () => {
  it('round-trips without data loss: parse(serialize(x)) === x', () => {
    fc.assert(
      fc.property(filterArbitrary, (filter) => {
        expect(parseFilter(serializeFilter(filter))).toEqual(filter);
      })
    );
  });
});
```

Behaviour Driven Development: lock business behaviour in plain english

```gherkin
Feature: Reserve inventory during checkout

  Scenario: Successful reservation when sufficient stock exists
    Given SKU "KB-900" has 10 units in stock
    When the OrderService requests a reservation of 3 units for order "ORD-42"
    Then the reservation status should be "CONFIRMED"
    And remaining available stock for "KB-900" should be 7

  Scenario: Reject reservation when stock is insufficient
    Given SKU "KB-900" has 2 units in stock
    When the OrderService requests a reservation of 3 units for order "ORD-43"
    Then the reservation should fail with reason "INSUFFICIENT_STOCK"
```

## Consumer-Driven Contract Test (Pact-Style)

```ts
// order-service/tests/inventory.contract.spec.ts
import { PactV3, MatchersV3 } from '@pact-foundation/pact';
const { like } = MatchersV3;

const provider = new PactV3({
  consumer: 'OrderService',
  provider: 'InventoryService',
});

describe('InventoryService Reservation Contract', () => {
  it('returns 201 and confirmation payload when stock is available', async () => {
    provider
      .given('SKU KB-900 has 10 units in stock')
      .uponReceiving('a valid stock reservation request')
      .withRequest({
        method: 'POST',
        path: '/api/v1/reservations',
        headers: { 'Content-Type': 'application/json' },
        body: {
          sku: 'KB-900',
          quantity: 3,
          orderId: 'ORD-42',
        },
      })
      .willRespondWith({
        status: 201,
        headers: { 'Content-Type': 'application/json' },
        body: {
          reservationId: like('res-98765'), // Type matcher: any string is valid
          status: 'CONFIRMED',              // Exact value matcher
          remainingStock: 7,
        },
      });

    await provider.executeTest(async (mockServer) => {
      // Runs the real OrderService HTTP client against Pact's local mock
      const client = new InventoryClient(mockServer.url);
      const result = await client.reserveStock('KB-900', 3, 'ORD-42');

      expect(result.status).toBe('CONFIRMED');
      expect(result.remainingStock).toBe(7);
    });
  });
});
```


* start with detailed plans (**not for every feature! don't overengineer it!**) but create concrete and clear plans, maybe tasks that need to be tackled, etc.


Roles I make AI play before shipping a feature:

```
Attacker: how would you break this?
Slow: network: what happens on bad 3G?
First-time: user: where will you get stuck?
Finance: what does it cost at 100x traffic?
Maintainer: what hurts to change in 6 months?
Dba: which query dies first?
& Screen: reader user: what can't you reach?
Tokyo: user: what breaks across time zones and languages?
On-call: what pages me at 3 am?
Privacy: lawyer: what personal data are we storing, and why?
```

Anti Slop Ground Rules for development:
https://www.slopmanifesto.com/


What the Top Companies Do Differently With AI Coding - Martin Harrysson & Prakhar Dixit, McKinsey
https://www.youtube.com/watch?v=21tuT-e4NVo
- rethink the actual process
	- *1 to 2-day cycles - agents run the night shift, humans review in the morning*
	- *review gate before shipping*
	- one discovery loop, orchestrator agent becomes the human interface
	- **standardized artifacts** - where to store context, artifacts and co
		- adr's 
		- specs
		- plans
- 2-4 person **pods** with new roles
	- Definer, Dev/QA
	- Builder, DevOps
	- ...
	- Orchestration and spec-writing
- edge is semantic layer:
	- ontology, knowledge graph, context on demand
	- **-> agents need the context of the people so people can be out of the loop**
	- document!


**// HOME REPO**
https://www.youtube.com/watch?v=hWe-j78vNpc
https://www.aihero.dev/the-home-repo-pattern

problem: different repos with different concerns
* acme/storefront
* acme/payments-api
* ...

**solution**:
* acme/home
	* Skills
	* Wiki
	* Tooling
	* **AGENTS.md**
		* Navigation pointers to other repositories
		* **scaling -> progressive disclosure**
			* docs/FRONTEND.md
			* docs/BACKEND.md
			* docs/INTERNAL.md
			* ...

always run from home/
tooling that links everything together

with karpathy-like llm wiki

```md
Set up a Home Repo with me: one git repo that holds my shared skills,
AGENTS.md and shared docs, and points at my other repos. I'll run my agent
from it.

## How to work

- Look up every fact yourself (filesystem, git, gh), using subagents for
  wide searches. Bring me only decisions.
- Put decisions to me in rounds. Number each question, give your
  recommended answer, and word it so "yes" accepts it. A question that
  depends on one still open waits for a later round.
- Until I approve the plan in Step 3, only read.
- Secrets stay where they are: leave .env and other secret files unread.

## Step 1: Inventory the repos

Find every git repo under my home directory, skipping dependency folders.
For each, record its path, remote, visibility (public or private) and
last commit date.

In the first round, ask:
- which repos the Home Repo points at (recommend those with recent commits)
- where it lives, and whether it's new or an existing repo (recommend a
  new private repo beside the others)
- whether it's personal or shared with a team
- which file my harness loads at session start: AGENTS.md, CLAUDE.md or
  both (recommend what my setup shows)

Done when every repo found is marked in or out, and the other three
questions are answered.

## Step 2: Inventory the shared material

Across the chosen repos and my user-level skill folders (such as
~/.agents/skills), list every skill (a folder with a SKILL.md), every
AGENTS.md and CLAUDE.md, and every doc written for agents: coding
standards, glossaries, ADRs.

Sort each item into one bucket:
- shared: true across repos
- duplicate: the same item in several places; diff the copies and mark
  the newest
- repo-specific: about one repo's code, commands or domain
- installed: from a published skills repo or marketplace

Done when every item sits in exactly one bucket.

## Step 3: Agree the plan

Show a table of every item, where it is now, and its destination:
- shared and duplicate: move to the Home Repo, one copy, newest version
- repo-specific: stays in its repo
- installed: stays installed

Under it, show the Home Repo's AGENTS.md: a short intro, then an
"Other Repos" section with one pointer per repo:

  <name> (<what it is>): <local path>. Clone from <remote> if missing.

Add a hint where a repo needs one, such as "read its AGENTS.md first".
Past about 20 repos, group the pointers into one file per area and point
at those files instead.

Settle open items in further rounds. Done when I approve the table and
the AGENTS.md.

## Step 4: Apply the plan

1. Create the Home Repo and its AGENTS.md. If my harness loads a
   different file, add that file as a one-line pointer to AGENTS.md.
2. Copy each shared item in, keeping skill folders whole.
3. In each child repo, on a new local branch, remove the copies that
   moved. Repo-specific material stays.
4. Commit in the Home Repo. Pushing is my call.

Done when every row of the table is applied. Report each row's outcome,
the branches you created in each repo, and anything you skipped, with
the reason.
```
risk of duplicating against other SSoT? or rather than point to SSoT of home...

**does work good with claude but not opencode**


--
https://micjm.com/blog/on-model-harness-interactions/
models have no preferred harness 


**models**
models.dev
https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/


**mattpocock/skills**

https://egm.dev/
https://chatgpt.com/share/6afca63d-67bc-83eb-b827-515995e59754?ogimg=plain
rich context, elephant, designs this back, fresh context, goldfish reviews this back, and flex any errors
risk is that goldfish always flags something



https://www.anthropic.com/research/components-of-agent-memory
https://hermes-agent.nousresearch.com/


https://youtu.be/IhyHUhPrsJk?is=IDFdEwhfReSoff2mhttps://steipete.me/posts/2025/optimal-ai-development-workflow
https://steipete.me/posts/just-talk-to-it


- Loop-until-green as a four-line script. `while ! bun run test; do opencode run "fix the failures, do not commit"; done` — the Ralph pattern. 80% of the loop node's value, zero install, works in Git Bash.


interesting take: https://github.github.com/gh-aw/gallery/ai-issue-triage/


https://cursor.com/cursorbench