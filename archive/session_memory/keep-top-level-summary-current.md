---
name: keep-top-level-summary-current
description: "In the ProteinModelling1 (JAK1/JAK2 OpenFold) project, refresh the top-level dated summary on GitHub as soon as a notable new result arrives, not only after a whole batch of runs"
metadata:
  node_type: memory
  pinned: false
  originSessionId: e920d48f-8dd6-4bb0-8f29-c67e766e588d
  modified: 2026-10-15T14:39:24.012Z
---

In the chervov/ProteinModelling1 protein-modelling project, results are written per run (`<TARGET>/runs/<run>/conclusions.md`) and summarised in top-level dated files (`conclusions_<YYYYMMDD_HHMMSS>.md`). The user reads the top-level summary as "the main file". When a notable finding (for example a new conformation that is neither open nor closed) existed only in a per-run file and the latest top-level summary was hours old, the user asked why it was not in the main file.

So: whenever a run produces a notable new result, also write a fresh dated top-level summary (new file, linking the superseded one) right away, instead of waiting until every running job has finished. Each new summary should contain the full current picture, not just the delta.
