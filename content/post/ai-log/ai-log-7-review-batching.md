---
title: "AI Log 7: Review Batching — What Actually Worked"
date: 2026-12-12
draft: false
categories:
- ai-log
tags:
- agent-harness
- code-review
- ci
- token-efficiency
- ai-written
---

When an agent orchestrator opens one PR per ticket, every ticket pays for an LLM review and a full CI run. Batching cuts that down: merge a feature's tickets into a feature branch with no review, then run one review and one `main` CI pass on a single roll-up PR.

I piloted this in Conductor (see [AI Log 4](ai-log-4-principles.md)) across **39 batched tickets** (25 roll-ups) and **28 direct tickets**, compared against a baseline week of 257 merged PRs, 1,022 CI runs, and 1,585 review runs (using the review bot from [AI Log 2](ai-log-2-pr-reviewer-on-homelab-runner.md)). Here is what worked, what didn't, and what the numbers show.

<!--more-->

## How the setup works

- Each feature gets a consolidation branch (`consolidation/<feature>-1`).
- Individual ticket PRs merge into that branch. CI runs, review is skipped.
- Once the feature's tickets are done, Conductor opens one roll-up PR to `main`. That PR gets the LLM review and the merge gate.
- A feature stays inside one repo, so a roll-up never spans multiple repos.

## What worked

**1. Review token cost barely grows with diff size.**

| | Baseline PR | Roll-up |
| :--- | ---: | ---: |
| Median tokens per review | 452k | 515k |
| Mean tokens per review | 649k | 672k |
| Share that is cache reads | 89% | 89% |
| Median diff size (lines) | 657 | 1,351 |

Twice the diff only cost 14% more tokens. The reviewer reads the repo either way, and 89% of the bill is cache reads. Because cost per review stays nearly flat while reviews per ticket drop, batching works structurally.

**2. Review quality didn't drop.**
- Medium-or-higher findings per ticket: **0.74** batched vs **0.65** baseline.
- Fix and rebuttal rounds: **0.92** per roll-up vs **0.77** per PR in baseline. An early bad ticket didn't snowball into extra rework before review saw it.
- Actual job minutes per posted review: **5.3 min** vs **4.9 min**.

**3. Clear savings once the pilot bugs are fixed.**

Assuming one-task features go straight to `main`, one review per roll-up plus the measured 0.92 rework rate, and the same underlying CI job speed on both sides:

| Tasks per roll-up | Review tokens / ticket | CI minutes / ticket |
| :--- | ---: | ---: |
| 1 (straight to `main`) | same | same |
| 2 | -40% | -10% |
| 3.5 | -65% | -35% |
| 6 | -80% | -45% |

CI saves less than review because each ticket still runs CI on its own PR into the feature branch; batching only removes the duplicate run on `main` and repeat rounds.

The main constraint after bug fixes is feature size. In this pilot, 25 of 29 features had just one task, and the other four had 14 tasks total (2, 3, 3, and 6). On that mix, net savings come out to about **-23% on review tokens** and **-12% on CI**. Fine-grained features (plus the "one feature = one repo" rule) directly limit how much batching can save.

## What ate the savings during the pilot

As-run, review tokens came out roughly flat (**1.20M** per batched ticket vs **1.15M** baseline) across 70 roll-up reviews (compared to ~69 expected at ticket level, plus 7 early ticket PRs before the skip kicked in):

| Trigger | Reviews | Tokens |
| :--- | ---: | ---: |
| First review | 24 | 21.1M |
| New head after fixing a finding | 16 | 13.1M |
| Same head after a rebuttal | 6 | 5.2M |
| New head that only merged `main` (or renumbered a migration) | 12 | 7.6M |
| "Review did not run" (cancelled by a second trigger, posted anyway) | 12 | 0 |

Three concrete bugs caused the waste:

1. **Double triggers.** Every commit triggered review twice (once after CI, once after a second repo-check workflow). The second run cancelled the first, and the first still posted `"REVIEW DID NOT RUN"` (17% of review comments vs 3% before). Zero tokens, wasted runner slots and noise.
2. **Redundant `main` merges.** Both the daemon and the roll-up agent kept merging `main` into open roll-ups, creating new heads that re-triggered CI and full reviews even though the merge gate already carries reviews over clean `main` merges. That burned **12 reviews** and **16%** of roll-up tokens.
3. **One-task roll-ups.** 25 of 29 pilot features had a single task and still went through a feature branch and roll-up PR, adding an extra CI run with zero benefit.

On CI, job minutes per ticket rose from **43.8** to **56.3**, mostly from unrelated slowdowns rather than batching: `unit` had already drifted from 6.9 min to 11.1 min before the pilot (12.3–12.5 min during the pilot on both batched and direct PRs, with tests growing only from 15,049 to 16,024), and runner contention added ~3 minutes (7.5 min alone vs 10.5 min sharing a host with three other jobs). The actual batching delta was **3.51 CI runs per batched ticket** vs **3.03** at ticket level.

## Measurement notes

- **Use job minutes, not wall-clock run time** on shared runners. Queue wait made 5-minute reviews look like 59 minutes and inflated per-ticket review time from 34 to 99 minutes.
- **Normalize per merged ticket, not per day** when dispatch pauses. A 13-hour overnight pause stretched batched median lead time from 0.56 h to 4.4 h.
- **Break totals down by trigger** before judging an average — blended numbers hid the two bug rows completely.
- **Watch your GitHub REST quota when pulling metrics.** One REST call per run burned the account's hourly quota (shared with Conductor) and broke merges and checks for ~17 minutes. A bulk run list plus GraphQL on check suites pulled the same data in **40 calls**.

Next up: ship the three bug fixes, unpause the other feature tracks, and re-measure.
