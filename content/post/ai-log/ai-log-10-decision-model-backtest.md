---
title: "AI Log 10: Backtesting a 0.6s Decision Model Across 998 Agent Runs"
date: 2026-12-29
draft: false
categories:
- ai-log
tags:
- agent-harness
- decision-models
- evaluation
- token-efficiency
- ai-written
---

Last week, my coding-agent setup (Conductor — see [AI Log 6](ai-log-6-outer-layer-over-harness.md)) spent **372 million tokens across 754 turns** on automated coordinator wake-ups — averaging **~500k tokens per turn**, with **97.2%** triggered by background events (tickets finishing, failing, or stalling) rather than human messages.

I put a fast decision model — Google's **`gemini-decision-2`**, a zero-output-token model that skips text generation and returns calibrated probabilities or choices in **~0.6 seconds** — in front of those wake-ups. The first version only skipped **3–10%** safely. Splitting that single check into narrow, fact-grounded questions and replaying **998 historical cases** in under three minutes showed how to eliminate ~90–100 of ~115 daily wake-ups — and why keeping your agent histories replayable is the highest-leverage habit in the whole setup.

<!--more-->

## Narrow questions + real facts vs. vague catch-all checks

The same `gemini-decision-2` model was already working well on **PR review risk tiering**: across **819 live PR reviews**, asking whether a diff was trivial enough to skip a full review (and whether it touched security or critical state) safely auto-passed **16% of PRs (131 / 819)** with **zero missed high-severity issues** (118 clean, 12 low, 1 medium).

The reason wake-up filtering failed wasn't the model — it was the input and question design:

- **Stripped inputs:** I was passing one-line notifications like *"a ticket finished; re-check your 3 open questions"* without including the actual open questions or project state.
- **One catch-all question:** I asked a single umbrella question across half a dozen unrelated events: *"Does the coordinator need to act now on these events, rather than just acknowledge them?"*

Even a frontier model cannot answer reliably from one-line stubs. Narrow questions with the actual context attached behave completely differently.

## Replaying 998 historical cases in under 3 minutes

Waiting 5–7 days for live shadow logs after every gate redesign is slow. Because the database already stores past runs, failures, agent questions, and human decisions with timestamps, I built a **point-in-time backtest**: reconstruct strictly what the system knew *before* each decision happened (zero outcome leakage) and replay it directly against `gemini-decision-2` across four parallel workers.

All **998 cases** finished in **168 seconds (~2.8 minutes)** with **zero errors** and **~630 ms median latency**.

Splitting the single wake-up check into the four actual event types — and passing real context — changed the results sharply:

1. **"A ticket finished — does this affect any open question?" (44% of wake-ups, 300 cases):**
   - Plain code (checking for a shared feature, link, or reference) dropped **91% (273 / 300)** at 0 ms.
   - Passing both the finished ticket and the actual open question text to `gemini-decision-2` skipped **98.7% (296 / 300)**, and its one high-confidence match (`p = 0.91`) was genuinely related. **Combined: ~99% skipped.**
2. **"A build or agent run failed" (300 failure escalations + 50 raw failure wakes):**
   - Historically, **86.3% (259 / 300)** resolved as a simple retry or resume.
   - At `>= 70%` confidence that auto-retry was safe, the decision model was right **56 / 57 times (98.2%)** and never auto-retried a task that needed a rethink. Uncertain cases escalated normally.
   - Checking raw failure wakes also exposed a pure-code bug: **62% (31 / 50)** were duplicates for tasks that already had an open failure being handled.
3. **"A worker agent asked a question" (298 cases):**
   - Given the question plus the project's brief and settled architecture notes, the model caught **93.1% (122 / 131)** of questions requiring human judgment (UI/design calls, security boundaries, product approvals, architecture shifts).
   - On questions it rated clearly routine, **zero** human or security questions slipped through (**100% precision**). Manual review of disagreements showed several cases where the model caught security or UI questions that the old routing had missed.
4. **"A task looks stalled" (50 cases):**
   - **82%** were no-ops (workers busy or waiting on an upstream step).

Net result: out of **~115 heavy 500k-token wake-ups a day**, **~90–100** are eliminated by plain code plus 0.6-second checks, leaving **~5–10 real judgment calls a day** for a heavyweight agent or human.

![Three-layer gate funnel](diagrams/ai-log-10-decision-funnel.svg)

## Four patterns where a decision model fits

One practical note: coding LLMs rarely suggest a decision model when asked how to cut token burn or noise — they reach for prompt edits, caching, or another subagent. Checking four concrete patterns makes the right spots obvious:

1. **Gatekeeping** (*Should we even launch this expensive agent?*) — skipping trivial PR reviews, dropping moot notifications, skipping no-op periodic checks.
2. **Tiering** (*Cheap model or heavy model up front?*) — routing simple tasks to lighter models and complex ones straight to stronger models.
3. **Routing** (*Auto-retry, rethink, or escalate to a human?*) — post-failure recovery, separating routine dev questions from product or security decisions.
4. **Filtering** (*Is this finding real and high-signal?*) — weeding out weak automated findings before anyone wastes a turn on them.

Alongside two operational defaults: **code before ML** (strip structural noise deterministically at 0 ms before calling any model, same as [AI Log 9](ai-log-9-enforce-rules-in-code-not-prompts.md)), and **fail closed** (always fall back to the heavier model or human on uncertainty, with a lightweight standard-LLM fallback if a decision API isn't available).

## The bigger habit: keep all histories replayable

The fast decision model was only half the win. The bigger reason this worked in an afternoon instead of a month is that **every run, event, escalation, and human decision was stored in a structured, timestamped history**.

Most agent setups treat logs as disposable text streams — fine for debugging one crash, useless for evaluation. If you instead keep structured histories that are **strictly replayable**:

- **Record the pre-decision snapshot, not just the outcome.** Store what the system knew *at the moment the decision was triggered* — inputs, open questions, status flags, and timestamps — separate from what happened afterward.
- **Prevent outcome leakage.** When replaying a past decision, rebuild the payload strictly from records timestamped *before* the decision resolved. Otherwise your backtest silently cheats.
- **Preserve the ground truth.** Log what actually happened next (retried cleanly, escalated to a human, fixed a real bug, turned out to be a no-op) so new gates can be scored against real outcomes instead of vibes.

Once your history is replayable, evaluation stops being a slow production experiment. Every time a new model drops, a prompt changes, or a new routing gate looks promising, you can replay a thousand real cases in three minutes, inspect the exact disagreements, and know whether an idea is worth shipping before touching production — and keep logging live accuracy afterward so drift never hides.
