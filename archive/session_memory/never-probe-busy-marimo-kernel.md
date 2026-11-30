---
name: never-probe-busy-marimo-kernel
description: Running execute-code against a busy molab/marimo kernel raises MarimoInterrupt and kills the running cell
metadata:
  node_type: memory
  type: feedback
  originSessionId: e920d48f-8dd6-4bb0-8f29-c67e766e588d
  modified: 2026-10-20T13:20:27.883Z
---

Never run `execute-code.sh` (or any `cm`/scratchpad call) against a molab sandbox while a
controller is running a cell there. The incoming execution raises `MarimoInterrupt` inside
whatever cell is currently running, killing it. The caller just sees
"Execution did not complete: the server ended the stream without a result", which looks like a
connection problem rather than something the probe itself caused.

**Why:** on 2026-10-20 a "check whether the GPU is busy" probe interrupted the AlphaFold weights
download on a freshly created JAK2 sandbox, and the controller logged
"attempt 1: run stopped with an error -> abort". Diagnosing it as a sandbox fault would have been
wrong — the probe was the fault.

**How to apply:** verify a run is alive from local artifacts only — the controller log, the
`run_*.log` heartbeat line, and its mtime. Those are written on the laptop and cost nothing.
Only talk to the kernel when no controller is attached. A corollary: "is the GPU actually busy?"
cannot be answered directly while work is in flight; the heartbeat plus a fresh log mtime is the
evidence to use instead. See [[molab-sandbox-lifetime-and-recovery]].
