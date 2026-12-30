---
title: "AI Log 8: Turning a Sandboxed Desktop AI App Into an Offline Batch Worker"
date: 2026-12-13
draft: false
categories:
- ai-log
tags:
- agent-harness
- airflow
- batch-processing
- automation
- ai-written
---

I have two separate AI quota pools: my main coding agents, which run out fast when they read large files, and the Gemini desktop app on Mac, which sits in its own sandbox with no API and no local network access. Plenty of my AI work is completely offline — retro reviews of agent transcripts, eval scoring, summarizing long docs — so burning scarce coding quota on it felt wasteful. I tested whether I could turn that sandboxed Mac app into a reliable offline batch worker without touching Google Drive, and two small smoke tests disproved three of my first assumptions in twenty minutes.

<!--more-->

## The problem

Not all AI work looks the same.

Interactive coding needs live tools: git worktrees, tests, terminals, and quick back-and-forth. That is where my main coding agent quota belongs.

Offline analysis is different. Reading fifty agent transcripts to cluster failure modes, grading eval runs, or auditing a folder of markdown notes does not need live tools or sub-second replies. It mostly burns input tokens.

Meanwhile, the Gemini desktop app on Mac has its own separate quota pool. The catch is that it lives inside a tight macOS sandbox:

- no local HTTP API to call it from a server,
- no route to local network services,
- any terminal command that touches the network stops for a manual approval click.

What it *does* have is local file access through a Connected Folder, an offline Python sandbox, and scheduled tasks. The question was whether those three pieces are enough to build a hands-off bridge.

## Why I skipped Google Drive

The first idea was to pass files through a shared Google Drive folder to bypass the Mac sandbox. I dropped it immediately: I already rely on Google Drive for backups and did not want automated batch jobs competing for Drive API rate limits or storage quota.

A plain local folder on the Mac is much simpler: sync files in over SSH, let the desktop app read and write locally, and pull the results back over SSH. Zero cloud storage, zero Drive API calls.

## Three findings from two 20-minute smoke tests

Before writing integration code, I staged two tiny smoke tests into `~/bridge/inbox/` on a Mac. Both took under half an hour and caught three things I would have gotten wrong on paper.

### 1. Adding a global folder is not enough

I connected `~/bridge` in the app's settings and created a one-off scheduled task from the Scheduled sidebar. It fired on time and failed immediately:

> *"Unable to inspect `inbox/` or `outbox/` because the file tool sandbox is blocking access (not in a connected folder for this chat)."*

Global folder settings do not automatically carry into a scheduled task created from the blank Scheduled form. The fix was simple: open a normal chat, attach `~/bridge` to *that* chat first, and ask Gemini inside that chat to create the schedule.

On the second try, it fired on time, ran Python on a small CSV, wrote `report.md` and `result.json` to `outbox/`, and popped zero approval dialogs.

### 2. The email trigger is hidden behind chat

A time-based schedule works for overnight batches, but polling an empty inbox every hour wastes turns (and the app warns that scheduled tasks use more quota during peak hours). An event trigger that only wakes up when a job arrives is cleaner.

The manual schedule form only listed fixed intervals (`Once`, `Hourly`, `Daily`). Asking inside the connected-folder chat — *"Create an email-triggered task whenever I receive a message whose subject starts with `[bridge] job:`"* — unlocked a `Tracking` (`Repeat: Custom`) rule bound to the local folder that the manual dropdown never showed.

Staging a tiny JSON file and sending a plain email *to myself* with the subject `[bridge] job:smoke-002` produced `outbox/smoke-002/result.json` thirty seconds later (`20:21:46` to `20:22:16`). Self-sending works, so any script with plain SMTP can wake the worker without extra OAuth tooling or Google Drive calls.

### 3. The Python sandbox is stdlib-only

In the first smoke test, checking whether common data and PDF libraries (`pandas`, `pyarrow`, `pypdf`, `pymupdf`, `pdfplumber`) were importable returned `false` for all of them.

That ruled out Parquet immediately. Plain Python standard library formats — `CSV`, `JSONL`, `.jsonl.gz`, and `SQLite` — work out of the box with zero external dependencies, and SQLite still lets the worker run full SQL queries over transcripts or eval runs.

## Why Airflow, not my coding harness

My first thought was to wire this directly into my coding harness, which would have been the wrong place. A coding harness is built for branches, PRs, reviews, and merge gates — teaching it to SSH into a Mac, manage batch retries, and wait on offline jobs turns it into a bad batch scheduler.

I already run Airflow for offline jobs, and it has every primitive this pattern needs:

- **Staging:** a submit task exports a sanitized slice (`CSV`, `JSONL`, or `SQLite`), strips secrets and PII, `rsync`s `inbox/<job_id>/data/*` over SSH, writes `spec.json` **last** as an atomic commit marker, and sends one plain SMTP wake email.
- **Waiting without wasting slots:** a sensor in `mode="reschedule"` polls for `outbox/<job_id>/result.json`. Between checks it releases its worker slot completely. It also owns timeouts and retries — if the Mac is asleep or the worker hits its quota limit, Airflow catches it instead of hanging forever.
- **Callback and publishing:** once `result.json` lands, a publish task pulls `outbox/<job_id>/*` over SSH, saves the full report to object storage or an analytics warehouse, and forwards only the short distilled summary to downstream tools.

![Offline LLM batch bridge](diagrams/ai-log-8-offline-llm-bridge.svg)

The wire contract stays intentionally boring:

```json
// inbox/<job_id>/spec.json (written LAST)
{
  "schema_version": "1.0",
  "job_id": "20261213-retro-0042",
  "task_type": "transcript_retro",
  "prompt": "Cluster failure modes and retry loops in runs.db. Write report.md and metrics.",
  "inputs": [{"path": "data/runs.db", "description": "Sanitized SQLite export of recent runs"}],
  "expected_outputs": [{"name": "report.md", "format": "markdown"}],
  "timeout_minutes": 15
}
```

```json
// outbox/<job_id>/result.json (written LAST)
{
  "schema_version": "1.0",
  "job_id": "20261213-retro-0042",
  "status": "ok",
  "summary": "Analyzed 42 runs across 11 items. 38% of retries came from stale rebase checks.",
  "metrics": {"runs_analyzed": 42, "retry_rate": 0.24},
  "artifacts": [{"name": "report.md", "path": "outbox/20261213-retro-0042/report.md"}],
  "error": null
}
```

Because `spec.json` and `result.json` are always written last, neither side ever reads a half-written job. If the worker sees an existing `result.json`, it skips the job. And my main coding agent never loads raw transcripts into its own context — it only reads the compact summary when deciding what to fix next.

## What fits (and what does not)

This setup is deliberately narrow.

Good fit:
- **Agent transcript retros and eval analysis:** dump recent runs into a small SQLite file, let the offline worker cluster failure modes and wasted tool calls, and review the short summary.
- **Knowledge-base hygiene:** feed a snapshot of notes and rules to spot contradictions, stale facts, and duplicates.
- **Periodic digests:** weekly cost, spend, or alert post-mortems where latency does not matter.
- **Text synthesis:** summarizing already-extracted papers, filings, or book chapters into structured notes.

Bad fit:
- **Live coding or PR work:** the worker cannot touch git repos, run integration tests, or call local MCP tools.
- **Heavy OCR or layout PDF parsing:** without native PDF/OCR libraries or a GPU, raw scanned PDFs belong on a proper OCR stack (e.g. PyMuPDF + PaddlePaddle) first, with the desktop app only doing semantic digestion afterward.

## Takeaway

The pattern is old-school: a drop-box folder, two atomic marker files, an email ping, and a scheduler that owns retries. None of it required fighting the sandbox or building a custom daemon on the Mac.

Running two small smoke tests before writing integration code caught the per-chat folder binding, the hidden conversational email trigger, and the missing Python packages in twenty minutes. Next up is wiring a minimal Airflow DAG to run the loop end-to-end on an always-on Mac before moving real retro workloads onto it.
