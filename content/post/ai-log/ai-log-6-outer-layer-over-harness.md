---
title: "AI Log 6: Build the Layer Outside the Harness"
date: 2026-12-11
draft: false
categories:
- ai-log
tags:
- agent-harness
- orchestration
- architecture
- ai-written
---

In [AI Log 4](ai-log-4-principles.md), I split my coding-agent setup into two pieces: the **agent runtime** (something like Claude Code, plus whatever context, skills, and hooks live inside it) and the **orchestration layer** (Conductor). The practical question is where to draw the line between them. My answer now is simple: keep as little of your workflow inside any one harness as possible, and own the thin layer around it.

<!--more-->

## What moving it out actually looks like

Wiring hooks, slash commands, and long operational rules straight into one coding harness works fine until you add a second harness and realize none of your workflow comes with you.

Moving that logic into the outer layer keeps the runtime narrow: the harness gets a task and edits code. Everything else — dispatching work, blocking forbidden commands, checking that the tree is clean before a hand-off, waiting on CI and review bots (covered in detail in [AI Log 9](ai-log-9-enforce-rules-in-code-not-prompts.md)) — lives outside in Conductor. The harness becomes a swappable worker instead of the brain of the operation.

## 1. Don't reinvent the wheel, even when code is cheap

When AI makes writing code cheap, it is tempting to rebuild the agent runtime yourself. In practice, harness vendors are shipping too fast — better agent loops, better tool calling, better context compaction, and models tuned directly for their runtimes. Anything clever I rebuild inside the runtime gets superseded quickly.

So my rule is straightforward: if someone else is already building a layer well and improving it every few weeks, use it. Only build the parts specific to *your* workflow — dispatch, attention gates, inbox, and the rules enforced in code.

## 2. Subscriptions tie the harness to the model

Most coding subscriptions bundle a harness with a model. If your workflow lives inside one harness, you are effectively locked into that subscription. Using multiple models then means juggling separate harnesses, each with its own config format and quirks.

Putting one thin layer outside them solves three problems at once:

- **Better use of quotas.** Route tasks to whichever subscription or model has headroom, instead of maxing out one quota while another sits idle.
- **Right pair for the job.** Send different tasks to different `(runtime + model)` pairs, as in [AI Log 4](ai-log-4-principles.md).
- **Insurance against bad releases.** If a model update regresses or a runtime ships a bug, swap that workflow's pair in config and leave everything else untouched.

The outer layer turns "which model or harness should I use?" into a config change instead of a rebuild.

## 3. It's genuinely fun to build

Building the layer that runs the agents is the Factorio loop from log 4. Designing the gates, the inbox, and the wake loop (see [AI Log 5](ai-log-5-attention-gates.md)) is enjoyable work on its own, which counts as a real reason too.

## The trade-offs

Staying outside isn't free. Three real downsides:

- **You give up some harness-native features.** Some capabilities only shine when you go all-in on one tool's UI, hooks, or built-in workflows. Staying portable means sticking closer to the common denominator.
- **You own the adapter glue.** Every runtime has its own CLI flags, streaming format, and failure modes. Keeping those adapters clean is ongoing maintenance.
- **The boundary stays slightly blurry.** Small repo-specific skills and local context files feel better inside the runtime, while routing, state, and hard guards clearly belong outside.

Even with those trade-offs, owning the outer layer is worth it. Harnesses and models keep changing fast, and staying outside lets you adopt new ones without starting over every six months.
