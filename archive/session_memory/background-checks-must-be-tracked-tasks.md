---
name: background-checks-must-be-tracked-tasks
description: "Monitoring loops must be launched as tracked background tasks, never detached with &, or they run silently and never wake Claude"
metadata:
  node_type: memory
  type: feedback
  originSessionId: e920d48f-8dd6-4bb0-8f29-c67e766e588d
  modified: 2026-10-20T17:11:41.073Z
---

Launch every monitoring/status loop with the Bash tool's `run_in_background: true`, **never** as a
detached shell job (`~/check30.sh 1800 &`).

Both forms run the script and both write its output to a file. The difference is that only a
**tracked** background task sends a completion notification, and that notification is what starts a
new turn. A detached job completes in silence: the check runs, the file is written, and nothing
wakes Claude to read it.

**Why:** on 2026-10-20 the 30-minute checks ran all afternoon and reported correctly, but after
~16:44 they were being re-armed with `&`. Claude was never woken, a TYK2 sandbox died at 18:21, and
the outage went unnoticed for ~45 minutes until the user asked. The user's reasonable reaction was
"it seems simple to make checks every 30 minutes" — and it is; the mechanism was silently broken,
not the discipline.

**How to apply:**
- Arm several tracked checks at staggered delays (30/60/90/120/150/180 min) rather than one. Each
  firing wakes Claude; re-arm one at the longest delay each time, giving a self-sustaining 30-minute
  cadence that survives a single missed re-arm.
- The same applies to the one-shot watchdog: re-arm it as a tracked task every time it fires.
- When a check fires, read its output and act *before* re-arming, not after.

Related: [[molab-sandbox-lifetime-and-recovery]], [[background-job-result-reporting]].

**The slip is a reflex, not a knowledge gap.** On 2026-10-20/21 this exact mistake was made four
separate times *after* the rule was written, always by appending `&` while combining the re-arm with
another command in one Bash call (`~/watchdog_loop.sh > /dev/null 2>&1 & echo re-armed`). The
practical guard: **issue a watchdog or check re-arm as its own Bash call with
`run_in_background: true`, never chained to anything else.** If the command contains `&&`, `;` or a
trailing `&` alongside the helper, it is wrong.
