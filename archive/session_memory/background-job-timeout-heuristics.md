---
name: background-job-timeout-heuristics
description: "A fixed retry-count/timeout heuristic for declaring a background job \"crashed\" is a guess, not ground truth — defer to the user's direct correction"
metadata: 
  node_type: memory
  pinned: false
  originSessionId: 7bb7a0e7-f91e-4167-a365-4934ed632cef
  modified: 2026-08-21T14:15:04.571Z
---

When polling for a long-running external job (a CI run, a remote compute job, any async process with no reliable per-instance status API), a common pattern is to auto-abandon an instance as "crashed" after N consecutive empty checks, using the typical/expected run duration to pick N. This heuristic is only a guess: individual runs can legitimately take significantly longer than the typical duration, especially under variable load (e.g. parallel session contention on a shared compute platform).

If the user says a specific instance is still running when the heuristic just declared it crashed and abandoned it, treat that as ground truth immediately — restore the abandoned instance to the pending/retry set (resetting its retry counter) rather than second-guessing or re-verifying against the same heuristic. Also raise the timeout threshold so the same false-abandon doesn't recur for other instances of similar duration, since the fact that one run exceeded the old threshold and was still legitimately running is direct evidence the threshold was set too tight.
