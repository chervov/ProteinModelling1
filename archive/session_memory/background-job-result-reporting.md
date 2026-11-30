---
name: background-job-result-reporting
description: "Don't report a background job's outcome from mid-run logs or read files it's still writing"
metadata: 
  node_type: memory
  pinned: false
  originSessionId: 7bb7a0e7-f91e-4167-a365-4934ed632cef
  modified: 2026-08-20T16:29:35.196Z
---

When a background job is updating a file (e.g. a checkpoint or results CSV) and the user asks a "what is the current value" question, or when reporting that job's outcome, don't read from or summarize a mid-run state — the job may still be writing. Two concrete failure patterns to avoid, both of which came up in a session running an hourly job-checking loop:

1. Answering a "current value" question by reading a file that a just-started background job is concurrently still updating, rather than checking whether that job has finished first (or telling the user it's still in progress).
2. Summarizing a background job's outcome from an intermediate log line (e.g. a per-version "X new, Y improved" merge message) instead of the job's actual final result line. A merge step can report "0 improved" while still adding brand-new coverage that, once combined with other data, does improve the overall outcome — the intermediate line alone doesn't capture that.

The general rule: when a background process is running, always wait for its actual completion signal and quote its final result before making claims about outcomes, and never read a file that process is actively writing to as if it already reflects the finished state.
