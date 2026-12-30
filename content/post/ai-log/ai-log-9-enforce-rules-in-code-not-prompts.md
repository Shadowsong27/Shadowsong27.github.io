---
title: "AI Log 9: Enforce Agent Rules in Code, Not Prompts"
date: 2026-12-14
draft: false
categories:
- ai-log
tags:
- agent-harness
- orchestration
- token-efficiency
- determinism
- ai-written
---

I prefer determinism over probability wherever I can get it, yet my own agent prompts still ballooned to **5,400 lines (~60,000 words)** across a dozen agents. Whenever an agent forgot to commit, ran slow integration tests, or sat polling CI, the quickest fix was adding another *"NEVER do X"* line to `CLAUDE.md`, `AGENTS.md`, or a system prompt — and the agents still slipped up.

Here is the framework I now use to decide what belongs in code versus what stays in a prompt, plus the measured results after rolling it out in Conductor.

<!--more-->

## Why prompts are the wrong tool for operational rules

When my orchestration layer (Conductor — see [AI Log 6](ai-log-6-outer-layer-over-harness.md)) felt slow and flaky, the root cause was asking prompts to do jobs code should handle:

- **You pay tokens on every turn.** The model re-reads your rules on every reply and retry. With ~170k tokens already in context, extra rules plus retry loops add up fast — one run burned 73 replies and 14.2M tokens mostly waiting on CI and review bots.
- **Prompts are probabilistic, not guarantees.** Following a rule 90% of the time still means 10% silent slips that waste a full round before the next stage catches them.
- **Prompts only grow.** Old lines rarely get deleted, so prompts eventually contradict your own code.

Code runs every time, costs zero tokens, and rejects bad state immediately. Lauren Tan (`poteto`) makes a similar point in her `pstack` skills (`principle-encode-lessons-in-structure`, `/no-prose`, `/correct`): if you are writing the same instruction a second time, fix it in code, types, lints, or tests instead.

## The A / A* / B / C test

My rule now is straightforward: **if code can decide it, code enforces it.** Prompts stay reserved for judgment calls.

Before adding or keeping a prompt rule, I sort it into one of four buckets:

| Class | What it is | Where it goes | Example |
| :--- | :--- | :--- | :--- |
| **A** | Code can check it | Validator, guard, lint, or state machine — delete the prompt line | "Don't hand off uncommitted files" → reject the hand-off in code |
| **A\*** | Code *already* checks it | Nowhere new — just delete the prompt line | Restating something the API already blocks |
| **B** | A live fact code can compute | Inject a `## Facts` block at launch or per turn | "Check if `main` moved" → merge in code and inject the diffstat |
| **C** | Real judgment call | Keep it in the prompt (short) | "Is this review comment worth fixing?" |

Default to **A**. Only use **C** when code genuinely cannot check the condition. A large chunk of a typical `AGENTS.md` disappears once you sort it this way.

## What this looks like in code

Build a few small, harness-neutral backend pieces once so every agent shares them:

- **Check at the door.** Validate clean git state, pushed commits, and required checks when the agent hands off (`route`, `submit`, or `merge`). On failure, reject the call with a clear error so the agent fixes it in the same turn.
- **Hard blocks.** Put banned commands and paths (like force-push or slow `tests/integration` runs) in config and block them before execution instead of repeating warnings across prompts.
- **Inject live facts.** Run routine git and status commands in code and pass a short `## Facts` block at turn start — merge status, diffstat, open tasks — instead of spending turns fetching them.
- **Fast verify checks.** Let each repo declare fast checks for changed files and run them automatically before accepting a hand-off.
- **Move waits out of the LLM loop.** Hand CI and review-bot polling to a small daemon, free up the agent slot, and only wake the agent if something fails. Clean PRs need zero wakes.
- **Gate new prompt rules.** Tag every proposed prompt rule A, B, or C; if it's A or B, implement it in code instead.

## Measured results

I rolled these code guards out in Conductor and compared before and after across ~3,850 runs and 480 PR waits (running the offline log analysis over ~78 MB of logs using the batch setup from [AI Log 8](ai-log-8-offline-llm-batch-delegation.md)).

Before shipping any code, simply auditing 10 live prompts (~52k words) against the codebase found **114 rules code already enforced** (~5,500 words of dead weight) and **5 bugs** where prompt and code contradicted each other — including one prompt referencing 15 tools that no longer existed.

Once the code guards went live (across both **coders**, which write the changes, and **builders**, which shepherd PRs through review and merge):

| Metric | Before | After | Change |
| :--- | ---: | ---: | ---: |
| Builder tokens / attempt (mean) | 1.93M | 1.16M | -39.9% |
| Builder wall time / attempt | 13.2 min | 6.2 min | -53.0% |
| Coder tokens / item (mean) | 17.8M | 8.2M | -54.1% |
| Coder rounds per item | 1.79 | 1.11 | -38.0% |
| Long retry loops (≥3 attempts) | 24.0% | 2.5% | -89.6% |
| Forbidden `tests/integration` calls / item | 0.92 | 0.00 | -100% |
| Clean PR waits (no builder wake) | n/a | 44.2% | baseline |

Three practical findings from the rollout:

- **Eliminating work beat shortening prompts.** Most of the token drop came from taking PR waits out of the agent loop and rejecting bad hand-offs at the door, not from trimming prose.
- **Prompts still grow back.** Even with the edit gate on, builder and coder prompts grew **+5%** in five days. A gate slows new rules, but you still have to prune old ones.
- **Same code, different harnesses, different outcomes.** The exact same code guards cut tokens 34% on one harness while tokens/attempt *increased* 39% on another (with coder failures ticking up from 1.8% to 3.6% outside an unrelated model outage). Always measure per harness.

## Two pitfalls to avoid

First, once code enforces a rule, **delete the prompt line** — keeping it "just in case" still burns tokens and drifts over time. Second, don't force real Class C judgment into brittle code; leave genuine trade-offs and taste in short, readable prompts.

Now whenever an agent misbehaves, I check whether code can block it, reject it, or inject the fact before touching any prompt file. Most of the time, it can.
