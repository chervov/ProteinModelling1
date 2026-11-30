---
name: molab-browser-tab-breaks-controller-session
description: Keeping a molab tab open while a controller runs renames the marimo session and detaches the controller from its running job
metadata:
  node_type: memory
  type: feedback
  originSessionId: e920d48f-8dd6-4bb0-8f29-c67e766e588d
  modified: 2026-10-20T14:45:03.271Z
---

Close every molab browser tab once a controller is attached and running. marimo **renames a session
when the browser reconnects**, which invalidates the `--session` id the controller is using. The
controller then logs, every couple of minutes:

```
attempt 1: kernel idle without result; inference {'dir': ..., 'rc': '', 'alive': True}
```

and the run log ends with "Execution did not complete: the server ended the stream without a
result. The --session id may be stale: marimo renames a session when the browser reconnects."

**Why:** on 2026-10-20 both the TYK2 and JAK2 controllers detached this way within ~20 minutes of
each other while a molab tab sat open on the notebooks list.

**How to apply:** `'alive': True` in that log line is the thing to read — it means the GPU job is
**still running** and the controller is only unable to follow it. This is usually self-healing: the
controller's poll loop keeps checking and picks the run up when it finishes, so do not kill or
relaunch it on seeing those lines. Relaunching risks losing the in-flight block, because results are
pushed only at the end of an 8-seed block.

Open molab in the browser only to recover a dead sandbox, and close the tab as soon as the sandbox
URL has been read out of the RSC payload — see [[molab-sandbox-lifetime-and-recovery]]. Related:
[[never-probe-busy-marimo-kernel]].
